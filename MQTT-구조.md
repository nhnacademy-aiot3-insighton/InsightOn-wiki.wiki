> 이 페이지는 Notion(AIOT-Team3-InsightON)에서 정리해 옮긴 내용입니다. 최신 원본은 Notion에서 확인하세요. (일회성 정리 — 자동 동기화 아님)

# MQTT 구조

## Payload Structure

```json
-- 공통 Payload 구조 --
{
  "value": <number>,
  "time": "<ISO 8601 timestamp>",
  "device_name": "<string>",
  "device_eui": "<string>"
}

-- 예시 --
{
  "value": 23.1,
  "time": "2026-07-06T15:10:06.254+00:00",
  "device_name": "AM107-067999",
  "device_eui": "24e124128c067999"
}
```

## Device × measurement 매칭표

| device_name | dev_eui | sensorType | location / point | 보내는 measurement |
|---|---|---|---|---|
| AM107-067999 | 24e124128c067999 | AM107 | 실습실 / 후면 오른쪽 | temperature, humidity, co2, activity, illumination, infrared, infrared_and_visible, pressure, tvoc |
| AM107-140101 | 24e124128c140101 | AM107 | 실습실 / 전방 우측 | temperature, humidity, co2, activity, illumination, infrared, infrared_and_visible, pressure, tvoc |
| EM500-CO2-152862 | 24e124126d152862 | EM500-CO2 | 실습실 / 후방 오른쪽 | temperature, humidity, co2, pressure |
| EM500-CO2-152590 | 24e124126d152590 | EM500-CO2 | 실습실 / 전방 좌측 | temperature, humidity, co2, pressure, battery |
| EM300-TH-151836 | 24e124136d151836 | EM300-TH | 사무실 밖 / 입구 오른쪽 | temperature, humidity |
| AM103-081175 | 24e124725d081175 | AM103 | 사무실 / 업무 공간 안쪽 | temperature, humidity, co2, battery |
| AM103-089152 | 24e124725d089152 | AM103 | 회의실 / (point 없음) | temperature, humidity, co2, battery |
| EM320-TH-389010 | 24e124785c389010 | EM320-TH | 사무실 / 사무공간 스위치 옆 | temperature, humidity, battery |
| WS301-180806 | 24e124141d180806 | WS301 | 실습실 / 앞문 | door |

## SensorType

| sensorType | 대수 | 역할 |
|---|---|---|
| AM103 | 2 | 온습도, CO2, 배터리 |
| AM107 | 2 | 다기능 (온습도, CO2, 활동감지, 조도, 적외선, TVOC) |
| EM300-TH | 1 | 온습도 |
| EM320-TH | 1 | 온습도, 배터리 |
| EM500-CO2 | 2 | CO2, 온습도, 기압 |
| WS301 | 1 | 문 열림/닫힘 (유일한 door 센서) |

## MQTT 토픽

ChirpStack이 발행한 표준 경로를 구독해서 데이터를 받아옵니다.

```
# 규격: application/{애플리케이션_UUID}/device/{장치_DevEUI}/event/up
application/96b4d719-f23f-40aa-9f94-a0f2d0354342/device/24e124128c067999/event/up
```

## 들어오는 원본 데이터 형식 (ChirpStack)

```json
{
  "deduplicationId": "0ca98469-3a4c-4b07-8dc1-cca37c838ac5",
  "time": "2026-07-09T05:04:07.650+00:00",

  "deviceInfo": {
    "tenantId": "84830715-69bb-4e77-be95-1062c8d47fbf",
    "tenantName": "ChirpStack",
    "applicationId": "96b4d719-f23f-40aa-9f94-a0f2d0354342",
    "applicationName": "광주 캠퍼스",
    "deviceProfileId": "df7d9b0b-5c23-4aa7-9d22-4c6055acbddb",
    "deviceProfileName": "AM107",
    "deviceName": "AM107-067999",
    "devEui": "24e124128c067999",
    "deviceClassEnabled": "CLASS_A",
    "tags": {
      "location": "실습실",
      "point": "후면 오른쪽"
    }
  },

  "devAddr": "0081d558",
  "adr": true,
  "dr": 2,
  "fCnt": 63194,
  "fPort": 85,
  "confirmed": false,
  "data": "A2fpAARogAZlOQAnAAYABWoTAAd9AgYIfZwACXPWJg==",

  "object": {
    "tvoc": 156.0,
    "infrared": 6.0,
    "humidity": 64.0,
    "co2": 1538.0,
    "temperature": 23.3,
    "illumination": 57.0,
    "activity": 19.0,
    "pressure": 994.2,
    "infrared_and_visible": 39.0
  },

  "rxInfo": [
    { "gatewayId": "24e124fffef5dccc", "rssi": -117, "snr": -9.2, "crcStatus": "CRC_OK" },
    { "gatewayId": "24e124fffef79304", "rssi": -61, "snr": 13.5, "crcStatus": "CRC_OK" }
  ],

  "txInfo": {
    "frequency": 922700000,
    "modulation": { "lora": { "bandwidth": 125000, "spreadingFactor": 10, "codeRate": "CR_4_5" } }
  },
  "regionConfigId": "kr920"
}
```

필드별 설명(요약):

- `devEui`: ★핵심★ 하드웨어 고유 식별 주소, RDB FK 매핑 키
- `object`: ★핵심★ 센서가 측정한 실제 환경 수치 데이터 (co2 1500 초과 시 환기 룰 트리거 대상)
- `rxInfo`/`txInfo`/`data`: 통계·물리계층 정보, 저장 시 버려도 됨

여기서 필요한 정보만 정제해서 InfluxDB에 적재합니다.

## 1차 정제

```json
{
  "time": "2026-07-09T05:04:07.650+00:00",
  "devEui": "24e124128c067999",
  "deviceName": "AM107-067999",
  "object": {
    "co2": 1538.0,
    "temperature": 23.3,
    "humidity": 64.0,
    "tvoc": 156.0,
    "illumination": 57.0,
    "activity": 19.0,
    "pressure": 994.2
  }
}
```

```java
// 필요한 패킷 데이터를 담을 DTO
import java.util.Map;

/**
 * 정제된 MQTT 패킷 데이터를 담는 불변 객체
 */
public record CleanTelemetryPacket(
    String time,
    String devEui,
    String deviceName,
    Map<String, Object> object
) {}
```

## 2차 가공

`groupId`, `locationId` 등 필수 데이터를 추가합니다.

```java
import com.influxdb.annotations.Column;
import com.influxdb.annotations.Measurement;
import java.time.Instant;
import java.util.Map;

/**
 * 어떤 가변 센서 메트릭이 들어와도 동적으로 필드를 생성해 적재하는 불변 객체
 */
@Measurement(name = "sensor_data")
public record DynamicTelemetryMeasurement(

    // TIME LAYER
    @Column(timestamp = true)
    Instant time,

    // TAG LAYER (검색 인덱스 - 고정)
    @Column(name = "group_id", tag = true)
    String groupId,

    @Column(name = "location_id", tag = true)
    String locationId,

    @Column(name = "device_eui", tag = true)
    String deviceEui,

    @Column(name = "device_name", tag = true)
    String deviceName,

    // DYNAMIC FIELD LAYER
    // Map 내부의 key-value가 InfluxDB의 개별 Field 컬럼들로 동적 분할 적재
    @Column
    Map<String, Object> fields
) {}
```

2차 가공까지 끝낸 데이터를 InfluxDB에 적재합니다. (자세한 클라이언트 설정은 [InfluxDB](InfluxDB) 페이지 참고)
