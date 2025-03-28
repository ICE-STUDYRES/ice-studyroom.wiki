# 개인 예약 API 테스트 설계 및 작성

시스템의 비즈니스 로직이 늘어날수록 이전 기능이 올바르게 작동하는지 불안감이 늘어나는건 어쩔 수 없는 것 같습니다.

따라서 새로운 기능을 추가하고나서 이전 기능을 테스트해보는 과정이 추가됩니다. 기능이 추가될수록 검증해야하는 테스트의 양은 기하급수적으로 늘어날 수 밖에 없습니다.

이런 면에서 테스트 코드를 작성함에 따라 검증에 필요한 인적 자원의 소요를 줄여주는 것과 개발자에게 심적 안정감을 주는 것이 가장 큰 이점인 것 같습니다.

테스트 코드를 작성하여 저 또한 안정감을 느끼고자 코드를 작성하고자 합니다.

## 테스트 코드 설계 기준

- 비즈니스 로직에 강결합 되어있는 로직은 느슨하게 수정
    - 테스트를 하기 위해 의존성 주입하기 어려운 코드가 존재합니다.
    - 따라서 필요에 따라 결합을 느슨하게 만들기 위해 비즈니스 로직을 수정하고자 합니다.
- 단위 테스트를 최대한 많이 생성하여 테스트에 소요되는 시간 최소화
    - 통합테스트에서는 단위테스트에 비해 많은 시간이 소요되기에 단위 테스트를 많이 생성해서 소요시간을 줄이고자 합니다.
- 다른 개발자가 보더라도 테스트 코드의 이유와 테스트 목표를 명확하게 명시
    - 작성된 테스트 코드는 다른 개발자에게 비즈니스 로직의 목표를 제시해야합니다. 테스트 코드의 존재 이유를 다른 개발자에게 설득할 수 있어야합니다. 이를 위해 주석 추가와 함수명 한글 작성을 통해서 해결하고자 합니다.
- 경계값/예외 상황 테스트 포함
    - 경계 값은 예외 케이스가 많이 발생할 확률이 큽니다. 저희 프로젝트는 시간에 따른 패널티 여부와 예약 성공 여부를 판별하기 때문에 시스템 정책에 맞는 비즈니스 로직이 수행되는지 확인해야합니다.
- 테스트 커버리지보다 "테스트 품질"을 우선
    - 테스트 작성을 무의미한게 양산하게 된다면 테스트 코드의 가독성과 유지보수 또한 불편해집니다.
    - 핵심 기능만을 간추려서 테스트 코드를 작성하려합니다.

## 개인 예약 생성 API 시나리오

### 개인 예약 생성 성공

- 정상적으로 스케줄을 예약 1시간 & 2시간
    - 예약 상태가 RESERVED로 변경되는지 확인
    - 예약 현재 인원이 1명 증가되는지 확인

### 개인 예약 생성 실패

- 시간이 만료된 스케줄을 예약 1시간 & 2시간
- 잘못된 계정으로 예약을 시도한 경우
- 단체예약 전용 방을 개인 예약 시도하는 경우
- 예약 가능한 횟수가 오버부킹되는 경우
- 패널티 상태에서 예약하는 경우

## 개인 예약 API

```java
	@Transactional
	public String createIndividualReservation(String authorizationHeader, CreateReservationRequest request) {
		// 예약 가능 여부 확인
		List<Schedule> schedules = findSchedules(request.scheduleId());
		validateSchedulesAvailable(schedules);
		RoomType roomType = schedules.get(0).getRoomType();
		if(roomType == RoomType.GROUP) throw new BusinessException(StatusCode.FORBIDDEN, "해당 방은 단체예약 전용입니다.");

		// JWT에서 예약자 이메일 추출
		String reserverEmail = tokenService.extractEmailFromAccessToken(authorizationHeader);

		// 예약자 확인
		Member reserver = memberRepository.findByEmail(Email.of(reserverEmail))
			.orElseThrow(() -> new BusinessException(StatusCode.NOT_FOUND,"예약자 이메일이 존재하지 않습니다: " + reserverEmail));

		// 패널티 상태 확인 (예약 불가)
		if (reserver.isPenalty()) {
			throw new BusinessException(StatusCode.FORBIDDEN, "사용정지 상태입니다.");
		}

		// 예약 중복 방지
		checkDuplicateReservation(reserverEmail);

		// 예약 객체 생성 및 저장
		String userName = reserver.getName();
		String userEmail = reserver.getEmail().getValue();
		Reservation reservation = Reservation.from(schedules, userEmail, userName, true, reserver);
		reservationRepository.save(reservation);

		// QR 코드 생성 및 저장
		String qrCodeBase64 = qrCodeUtil.generateQRCode(userEmail, reservation.getId().toString());
		qrCodeService.saveQRCode(userEmail, reservation.getId(), request.scheduleId().toString(), qrCodeBase64);

		// 스케줄 업데이트 (currentRes 증가 및 상태 변경)
		for (Schedule schedule : schedules) {
			if (!schedule.isCurrentResLessThanCapacity()) {
				throw new BusinessException(StatusCode.BAD_REQUEST, "예약 가능한 자리가 없습니다.");
			}

			schedule.setCurrentRes(schedule.getCurrentRes() + 1); // 개인예약은 현재사용인원에서 +1 진행
			if (schedule.getCurrentRes() == schedule.getCapacity()) { //예약 후 현재인원 == 방수용인원 경우 RESERVE
				schedule.updateStatus(ScheduleSlotStatus.RESERVED);
			}
		}

		scheduleRepository.saveAll(schedules);
		sendReservationSuccessEmail(roomType, reserverEmail, new HashSet<>(), schedules.get(0));

		return "Success";
	}

```

### 예약 가능한 시간 확인하는 함수

```java
	private void validateSchedulesAvailable(List<Schedule> schedules) {
		LocalDateTime now = LocalDateTime.now();

		if (schedules.stream().anyMatch(schedule -> {
			LocalDateTime scheduleStartDateTime = LocalDateTime.of(schedule.getScheduleDate(), schedule.getStartTime());
			return !schedule.isAvailable() ||
				!schedule.isCurrentResLessThanCapacity() ||
				scheduleStartDateTime.isBefore(now); // 현재 시간보다 이전이면 예외 발생
		})) {
			throw new BusinessException(StatusCode.BAD_REQUEST, "예약이 불가능합니다.");
		}
	}
```

- 현재 시간을 LocalDateTime.now( )로 생성하고 있습니다.
- 현재 시간을 LocalDateTime 객체를 활용할 경우 테스트 코드에서 테스트를 위한 시간을 주입하기 어렵습니다.

### 현재 시간 설정을 위한 객체를 생성해서 테스트하기

```java
class IndividualReservationTest {
		// .. 다른 코드
    @DisplayName("스케줄 시간이 과거이면 예외 발생")
    @Test
    void shouldThrowException_WhenScheduleIsInPast() {
        LocalDateTime now = LocalDateTime.now();
        Schedule pastSchedule = createSchedule(now.toLocalDate().minusDays(1), LocalTime.of(10, 0), true, 0, 5);

        assertThrows(BusinessException.class, () -> validateSchedulesAvailable(List.of(pastSchedule)));
    }

    private Schedule createSchedule(LocalDate date, LocalTime startTime, boolean available, int currentRes, int capacity) {
        return Schedule.builder()
            .roomType(RoomType.INDIVIDUAL)
            .scheduleDate(date)
            .startTime(startTime)
            .endTime(startTime.plusHours(1))
            .roomNumber("305-1")
            .roomTimeSlotId(1L)
            .currentRes(currentRes)
            .minRes(1)
            .capacity(capacity)
            .status(available ? ScheduleSlotStatus.AVAILABLE : ScheduleSlotStatus.UNAVAILABLE)
            .dayOfWeek(DayOfWeekStatus.MONDAY)
            .build();
    }
    // ..다른 코드
}
```

- 스케줄 객체를 직접 만든다하더라도 예약 가능한 시간은 현실 시간에 의존하게 되기에 테스트 코드의 결과가 변한다는 문제가 발생합니다.
- 그렇기에 성공적으로 테스트를 진행하기 위해서는 시간을 직접 변경해줘야하는 문제가 발생합니다.

그러나 운영을 앞두고 있는 시스템이기 때문에 코드 변경을 최소화하면서 테스트 가능한 비즈니스 로직으로 구현하고자 하였습니다.

현재 비즈니스 로직은 서버 시간에 강하게 의존하고 있어 테스트가 어렵습니다. 이를 해결하기 위한 가장 스프링다운 방식은 시간을 외부에서 주입받는 것입니다.

이에 따라 코드 변경을 최소화하면서도 테스트가 가능한 구조로 개선하기 위해 `Clock`을 사용하여 시간 값을 주입받는 방식을 선택하였습니다.

### Clock을 활용한 LocalDateTime.now( ) 주입

```java
	private void validateSchedulesAvailable(List<Schedule> schedules) {
		LocalDateTime now = LocalDateTime.now(clock);

		if (schedules.stream().anyMatch(schedule -> {
			LocalDateTime scheduleStartDateTime = LocalDateTime.of(schedule.getScheduleDate(), schedule.getStartTime());
			return !schedule.isAvailable() ||
				!schedule.isCurrentResLessThanCapacity() ||
				scheduleStartDateTime.isBefore(now); // 현재 시간보다 이전이면 예외 발생
		})) {
			throw new BusinessException(StatusCode.BAD_REQUEST, "예약이 불가능합니다.");
		}
	}
```

- 이렇게 Clock을 주입해주면 테스트 코드에서 Clock 객체를 활용해서 시간을 제어하고 테스트에 용이하게 수정이 가능합니다.
- 결론적으로 서버의 현재 시간에 강하게 결합되어있는 비즈니스 로직의 결합도를 낮출 수가 있었습니다.
- 변경이 최소화되며 테스트를 가능하게끔 하기에 Clock 객체를 사용하기로 하였습니다.

### Clock 객체 사용

Clock은 Java 8부터 제공되는 시간 주입 도구로, `LocalDateTime.now(clock)`과 같이 사용하여 **현재 시간에 대한 의존성을 외부로 분리**할 수 있게 도와주는 클래스입니다.


### Clock객체를 비즈니스 로직에 넣을 수 있게 설정

```java
@Configuration
public class AppConfig {

	@Bean
	public Clock clock() {
		return Clock.systemDefaultZone();
	}
}
```

### 비즈니스 로직에 Clock 주입

```java
	private void validateSchedulesAvailable(List<Schedule> schedules) {
		LocalDateTime now = LocalDateTime.now(clock);

		if (schedules.stream().anyMatch(schedule -> {
			LocalDateTime scheduleStartDateTime = LocalDateTime.of(schedule.getScheduleDate(), schedule.getStartTime());
			return !schedule.isAvailable() ||
				!schedule.isCurrentResLessThanCapacity() ||
				scheduleStartDateTime.isBefore(now); // 현재 시간보다 이전이면 예외 발생
		})) {
			throw new BusinessException(StatusCode.BAD_REQUEST, "예약이 불가능합니다.");
		}
	}
```

- 이전에는 비즈니스 로직은 백엔드 어플리케이션의 시간에 의존하고 있기에 테스트에 용이하지않았습니다.
- 비즈니스 로직에 Clock 객체 주입
- 외부에서 Clock을 조작해준다면 쉽게 원하는 테스트 시간을 설정할 수 있습니다.

### JavaDoc

```java
/**
 * 📌 테스트명: [테스트_이름]
 *
 * ✅ 목적:
 *   - [이 테스트의 핵심 목표를 명확히 설명]
 *
 * 🧪 시나리오 설명:
 *   1. [시나리오 흐름 순서대로 나열]
 *   2. ...
 *   3. ...
 *
 * 📌 관련 비즈니스 규칙:
 *   - [이 테스트와 관련된 도메인/비즈니스 규칙을 명시]
 *   - [필요 시 여러 줄로 작성]
 *
 * 🧩 검증 포인트:
 *   - [어떤 메서드가 호출돼야 하는가?]
 *   - [어떤 상태 변화가 발생해야 하는가?]
 *   - [응답값은 어떻게 나와야 하는가?]
 *
 * ✅ 기대 결과:
 *   - [테스트가 성공할 때 기대하는 시스템의 최종 상태나 결과]
 *   - ...
 */

```

주석을 활용한 테스트 코드의 검증 대상과 시나리오를 문서화할 수 있게 하도록 하였습니다.

## 테스트 코드 작성

```java
@ExtendWith(MockitoExtension.class)
class IndividualReservationTest {
	// .. 코드 생략
	
	@BeforeEach
	void setUp() {
		email = "user@hufs.ac.kr";
		token = "Bearer valid_token";
		firstScheduleId = 1L;

		firstSchedule = mock(Schedule.class);
		secondSchedule = mock(Schedule.class);
	}

	@DisplayName("정상적으로 스케줄을 1시간 예약 성공")
	@Test
	void 개인_예약_1시간_성공() {
		// given
		CreateReservationRequest request = new CreateReservationRequest(
			new Long[]{firstScheduleId},
			new String[]{} // 개인 예약이라 참여자 없음
		);

		시간_고정_셋업(12, 30);
		스케줄_설정(firstSchedule, firstScheduleId, ScheduleSlotStatus.AVAILABLE, RoomType.INDIVIDUAL, 13, 30);
		스케줄_인원_제한_설정(firstSchedule, 6, 0);
		예약자_패널티_설정(false);
		QrCode_생성();

		// 이메일 발송 제거
		doNothing().when(reservationService).sendReservationSuccessEmail(any(), any(), any(), any());

		// when
		String result = reservationService.createIndividualReservation(token, request);

		// then
		assertEquals("Success", result);
		verify(scheduleRepository).saveAll(anyList());
		verify(reservationRepository).save(any(Reservation.class));
		verify(qrCodeService).saveQRCode(eq(email), eq(123L), eq(request.scheduleId().toString()), eq("fake-qrcode"));
	}
	
	// .. 코드 생략
	
}
```

- 시간_고정_셋업(12, 30)이라는 헬퍼 메서드를 작성하여 Clock 객체를 활용한 시간 설정을 부여할 수 있었습니다.

## DRY 원칙을 준수하기 위한 헬퍼 메서드 작성

```java
	void 시간_고정_셋업(int hour, int minute) {
		LocalDateTime fixedNow = LocalDateTime.of(2025, 3, 22, hour, minute);
		given(clock.instant()).willReturn(fixedNow.atZone(ZoneId.systemDefault()).toInstant());
		given(clock.getZone()).willReturn(ZoneId.systemDefault());
	}

	void 스케줄_설정(Schedule schedule, Long scheduleId, ScheduleSlotStatus scheduleSlotStatus, RoomType roomType, int hour, int minute) {
		given(schedule.getScheduleDate()).willReturn(LocalDate.of(2025, 3, 22));
		given(schedule.getStartTime()).willReturn(LocalTime.of(hour, minute));
		given(schedule.isAvailable()).willReturn(true);
		given(schedule.isCurrentResLessThanCapacity()).willReturn(true);
		given(schedule.getStatus()).willReturn(scheduleSlotStatus);
		lenient().when(schedule.getRoomType()).thenReturn(roomType);
		given(scheduleRepository.findById(scheduleId)).willReturn(Optional.of(schedule));
	}

	void 스케줄_인원_제한_설정(Schedule schedule, int capacity, int curResCnt) {
		lenient().when(schedule.getRoomNumber()).thenReturn("305-1");
		given(schedule.getCapacity()).willReturn(capacity);
		given(schedule.getCurrentRes()).willReturn(curResCnt);
	}

	void 예약자_패널티_설정(boolean isPenalty) {
		given(tokenService.extractEmailFromAccessToken(token)).willReturn(email);

		Member member = Member.builder()
			.email(Email.of(email))
			.name("도성현")
			.isPenalty(isPenalty)
			.build();

		given(memberRepository.findByEmail(Email.of(email))).willReturn(Optional.of(member));
	}

	void QrCode_생성() {
		given(reservationRepository.save(any())).willAnswer(invocation -> {
			Reservation reservation = invocation.getArgument(0);
			reservation.setId(123L);
			return reservation;
		});

		given(qrCodeUtil.generateQRCode(eq(email), anyString())).willReturn("fake-qrcode");
	}
```

- 헬퍼 메서드를 작성하여 여러 테스트 코드에서 중복되는 로직을 분리하여 사용할 수 있게 하였습니다.
- `given(clock.instant()).willReturn(fixedNow.atZone(ZoneId.systemDefault()).toInstant());`
    - clock 객체에 시간을 주입하여 원하는 예약 가능 시간, 예약 만료 시간 등 다양한 시간대의 테스트를 보다 편하게 작성이 가능해졌습니다.

### 참고자료

https://medium.com/@jojiapp/junit-localdatetime-now-mocking-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0-fb24119976f1

https://code-run.tistory.com/82