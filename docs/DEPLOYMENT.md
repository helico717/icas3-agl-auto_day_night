> **한국어 번역본** (원본 문서: [DEPLOYMENT.zh.md](DEPLOYMENT.zh.md))

# 배포, 수동 전체 재부팅 및 롤백

적용 대상: AGL root를 이미 획득했고 시스템을 독립적으로 복구할 수 있으며 본인 차량의 펌웨어와 파일 해시를 검증한 유지보수자. **본 문서는 "모든 S2995에 바로 설치 가능"하다는 보증이 아닙니다.** 이번 라운드 실차에서는 성공이 확인되었으나 작업 중에는 차량을 운행할 수 없으며 센터 디스플레이를 일시적으로 사용할 수 없게 됩니다.

## 반드시 지켜야 할 순서

**먼저 스테이징 및 백업 → runtime-mask → HMI 중지 → 점유 리더(reader) 없음 확인 → 교체 및 검증 → 사용자 수동 전체 재부팅.** 롤백 시에도 마찬가지로 서비스를 먼저 중지하고 파일 점유 상태를 확인합니다. 예외적인 온라인 핫스왑 절차는 없습니다.

- 실행 중인 `viewhandler.jar`에 대해 `cp`, `cat >`, SCP 덮어쓰기 또는 압축 해제 덮어쓰기를 수행할 수 없습니다.
- 스테이징 업로드는 반드시 `/data/` 아래 새 디렉터리를 사용하며 `/vw/hmi/Resources/skin1/`에 직접 업로드하지 않습니다.
- `MainPID=0`만 보고 쓰기를 진행해서는 안 됩니다. 이전 JVM, 보조 프로세스 또는 다른 리더가 여전히 파일을 점유하고 있을 수 있습니다.
- SMACK 보존을 `cp -a`에 의존하지 마세요. 실차에서 레이블이 보존되지 않는 경우가 발생했습니다.
- 순정 공유 캐시를 지우거나 재구성하지 않으며, 브리지 JAR를 추가하지 않고 전역 SMACK 규칙도 수정하지 않습니다.
- 설치 도구는 서비스를 중지/시작하거나 서비스 구성을 수정하거나 기기를 재부팅하지 않으며, 이러한 동작은 유지보수 절차에 따라 별도로 수행해야 합니다.

## 장애가 부팅 자동 실행에 걸리지 않도록 막아야 하는 이유

**HMI 변경 사항은 검증 없이 바로 부팅 자동 실행에 연결하지 마세요. 변경으로 인해 HMI 시작이 실패하거나 watchdog 타임아웃이 발생하면 기기 전체가 재부팅될 수 있으며, 매 부팅마다 계속 같은 고장 버전을 불러오면 무한 재부팅 루프에 빠질 수 있습니다.**

점검된 순정 `vw-hmi.service`는 `Type=notify`이며 `WatchdogSec=1min`과 `FailureAction=reboot-immediate`를 포함합니다. 이는 시스템 재부팅 경로가 존재함을 의미하며 일반 UI 오류가 발생할 때마다 무조건 재부팅된다는 뜻은 아닙니다. 루프가 발생하는 조건은 장애가 지속되면서 실패 처리를 반복 트리거하는 경우입니다. watchdog이나 `FailureAction`을 수정해 오류를 가리지 마시고 자동 반복 재시작 시도도 하지 마세요.

본 프로젝트는 추가 자동 시작 서비스를 넣지 않습니다. `viewhandler.jar`는 여전히 순정 HMI가 불러오므로 **교체 후 순정의 다음 시작 시에도 새 버전이 로드됩니다**. runtime mask는 이번 오프라인 유지보수 동안만 사용되며, 전체 시스템 재부팅 후에는 `/run`이 재생성되어 임시 mask가 사라지고 순정 서비스가 기존 절차대로 다시 시작됩니다. 이는 재부팅을 가로지르는 격리 메커니즘이 아니므로 부팅 후 고장 버전 로딩을 막아주지 못합니다.

새 변경 사항을 시도하기 전에 반드시 HMI 이상 시 사용할 수 있는 SSH/콘솔 복구 진입점과 해당 차량의 정상 버전 백업을 확보해야 합니다. 아직 검증이 끝나지 않은 변경 사항은 먼저 가상 환경에서 확인하고, 가능할 때 통제되고 복구 능력을 갖춘 환경에서 부팅을 점검한 뒤 일상 사용에 투입하세요. 자동 설치, 자동 복구 또는 무한 재시도 작업을 추가하지 마세요.

## 지원 입력 및 도구 경계

현재 빌더는 아래 원본 파일만 허용합니다:

| 파일 | SHA-256 |
|---|---|
| 원본 `viewhandler.jar` | `9bd5764fabe2cf79e5193f2dd39c38954f6170a8f016c229c133e2b8165a1ce1` |
| 원본 `MIBHMI-STD-HCN1.1.134-bin.jar` | `c27e37f93b9877c023487af8566e5cb33b9475835fcee6fe1b68f6c8affc7e17` |

**배포 도구와 빌더의 입력 범위는 다릅니다.** 현재 공개된 `safe-update/main.go`는 이번 라운드 실차에서 사용한 설치 게이트를 그대로 유지하며, `prepare`는 차량에 이미 있던 직전 정상 메뉴 버전만 허용합니다:

```text
9113535ba604511c41229bf00201ab4840126966f2fa8f09668f25a564d42c85
```

임의의 순정 JAR를 허용하지 않으며, 이미 설치된 이번 라운드 신버전을 재설치 시작점으로 허용하지도 않습니다. **차량에 해당 정상 버전이 없다면 아래 설치 단계에서 거부되며, baseline이나 manifest를 변조하거나 게이트를 제거하지 마세요.** 순정 최초 설치 또는 다른 업그레이드 시작점에서는 별도의 독립 버전 적응 작업이 선행되어야 하며, 본 문서는 범용 절차를 제공하지 않습니다. 저장소는 과거 또는 현재 제조사 JAR를 배포하지 않습니다.

이번 라운드 실차 검증이 완료된 설치 결과물 해시:

```text
283ed23a372531d1d2274d459e14b096474dbb717f4a618791bb38148c396460
```

직접 빌드할 때는 실제 생성된 `build.json`과 SHA-256으로 전송 및 설치 일관성을 검증해야 하며, JDK/Go 버전이 다르면 파일 해시가 달라질 수 있습니다. 동일한 파일 해시를 얻지 못했다면 테스트된 바이너리와 완전히 일치한다고 볼 수 없습니다. 배포 도구는 업로드된 후보의 해시를 기록하지만 후보 코드와 출처에 대한 검토를 대신하지는 않습니다.

## 1. 로컬 머신에서 준비

저장소 루트 디렉터리에서 일회성 Linux ARM64 업데이트 도구를 빌드합니다:

```sh
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 \
  go build -o /tmp/daynight-update-linux-arm64 safe-update/main.go
```

README에 따라 후보 JAR를 생성합니다. 먼저 가상 HMI에서 메뉴를 확인하고 `build.json`을 보관하세요. 아래에서는 `root@10.173.189.1`을 연결 예시로 사용하므로 본인 헤드유닛 주소로 바꾸세요.

차량 정차 및 P단 체결 후 먼저 상태와 현재 해시를 읽습니다:

```sh
ssh root@10.173.189.1 'systemctl show vw-hmi.service -p ActiveState -p SubState -p MainPID; sha256sum /vw/hmi/Resources/skin1/viewhandler.jar; df -h /data /vw'
```

현재 해시가 위 설치 시작점과 일치하는지 확인하고, 원본 파일·권한·레이블 기록 및 사용 가능한 독립 복구 채널을 유지하세요. 버전 검사를 우회하려고 manifest를 수동 수정하지 마세요.

## 2. 스테이징과 백업만 수행 (실행 파일 쓰기 금지)

아래는 새 설치 예시 디렉터리이며, **이번 라운드 실차에 이미 존재하는 디렉터리와는 다릅니다**. 과거 백업을 덮어쓰지 않도록 디렉터리는 존재하지 않아야 합니다. 명령이 실패하면 먼저 원인을 확인하고 기존 백업을 삭제해 재시도하지 마세요.

```sh
ssh root@10.173.189.1 \
  'test ! -e /data/vw-daynight-new-upload && mkdir -m 700 /data/vw-daynight-new-upload'

scp /tmp/daynight-update-linux-arm64 \
  root@10.173.189.1:/data/vw-daynight-new-upload/update
scp /path/to/new-candidate-directory/viewhandler.candidate.jar \
  root@10.173.189.1:/data/vw-daynight-new-upload/candidate.jar
scp safe-update/restore.sh \
  root@10.173.189.1:/data/vw-daynight-new-upload/restore.sh

ssh root@10.173.189.1 '
  chmod 700 /data/vw-daynight-new-upload/update &&
  /data/vw-daynight-new-upload/update prepare \
    /data/vw-daynight-new /data/vw-daynight-new-upload/candidate.jar &&
  cp /data/vw-daynight-new-upload/restore.sh /data/vw-daynight-new/restore.sh &&
  cat /data/vw-daynight-new/manifest.json &&
  sha256sum /data/vw-daynight-new/before.jar /data/vw-daynight-new/candidate.jar
'
```

구형 헤드유닛에 SFTP 하위 시스템이 없을 때는 로컬 SCP 명령에 `-O`를 추가해 구 SCP 프로토콜을 사용하세요. 도구를 순정 시작 경로에 업로드하지 마세요.

`prepare`는 정상 버전 시작점을 검증하고 새 백업 디렉터리를 생성한 뒤 `before.jar`, `candidate.jar`를 복사하고 `manifest.json`을 생성합니다. 이 시점에는 대상 파일을 쓰지 않으며 서비스도 중지하지 않습니다. 해당 차량의 백업을 로컬 머신에도 별도 저장하고 후보 해시가 로컬 빌드 출력과 일치하는지 확인하세요. 복구 스크립트와 도구가 확실히 존재함을 먼저 확인한 뒤에 센터 디스플레이를 중지하세요.

## 3. 먼저 HMI를 일시 중지해 유지보수 중 자동 재시작 차단

아래 작업은 센터 디스플레이를 일시적으로 사용할 수 없게 만들므로 반드시 차량이 정차했고 HMI 중단을 허용할 수 있을 때만 실행하세요:

```sh
ssh root@10.173.189.1 '
  systemctl mask --runtime vw-hmi.service &&
  systemctl stop --no-block vw-hmi.service
'
```

이어서 상태를 확인합니다. 여전히 `deactivating` 상태라면 종료될 때까지 기다린 후 다시 확인하며 **즉시 파일을 덮어쓰지 마세요**:

```sh
ssh root@10.173.189.1 '
  systemctl show vw-hmi.service -p ActiveState -p SubState -p MainPID
  readlink /run/systemd/system/vw-hmi.service
  /data/vw-daynight-new-upload/update inspect /vw/hmi/Resources/skin1/viewhandler.jar
'
```

`ActiveState=inactive`, `SubState=dead`, `MainPID=0`, runtime 링크가 `/dev/null`을 가리킴, 그리고 `Readers: []`가 표시되어야 합니다. `inspect`는 리더만 스캔하며 전체 상태/runtime mask/레이블 검사는 `apply`가 강제로 수행합니다.

상태 확인에 실패하거나, 프로세스가 종료되지 않거나, 권한이 부족하거나, 스캔을 완료할 수 없는 경우 설치를 중단하고 원인을 진단하세요. `--force`는 사용할 수 없습니다(도구에도 해당 옵션이 없음). 속도를 내겠다고 프로세스를 강제 종료한 뒤 무작정 덮어쓰지 마세요.

## 4. 오프라인 적용 및 검증

위 조건을 모두 확인한 뒤:

```sh
ssh root@10.173.189.1 '
  /data/vw-daynight-new-upload/update apply /data/vw-daynight-new &&
  sync &&
  sha256sum /vw/hmi/Resources/skin1/viewhandler.jar &&
  systemctl show vw-hmi.service -p ActiveState -p SubState -p MainPID
'
```

도구는 현재 파일과 백업 해시 일치, 후보 해시 일치, HMI `inactive`, runtime mask 존재, 제조사 JVM 부재, 대상 inode의 FD/메모리 매핑 리더 부재를 검사하며 완전한 검사가 불가능할 때는 거부합니다. 쓰기 전에 원래 접근 레이블이 `hmi::sub`인지 확인합니다. 리더가 중지된 조건에서 원래 inode를 유지한 채 내용을 쓰고, 쓰기 후 해시, inode, 소유자(owner), 모드(mode), SMACK을 대조합니다.

여기서 inode를 유지하는 이유는 원래 권한과 레이블을 보존하기 위함이며, **실행 중인 inode에 쓰기를 허용한다는 뜻이 절대 아닙니다**. 쓰기/검증 실패 시 도구는 가능한 조건에서 이번 쓰기 직전 내용을 복구하려 시도하고 오류를 보고합니다. 전원 차단, 저장장치 고장 또는 복구 자체의 실패는 이 메커니즘으로 보장되지 않습니다. 오류가 발생하면 신버전 시작을 진행하지 마세요.

대상 JAR만 교체되며 나머지 순정 파일은 설치 전과 동일하게 유지되어야 합니다. 업데이트 도구에는 자동 재부팅, 자동 시작 또는 자동 반복 설치 동작이 없습니다.

## 5. 배포 후 반드시 수동 전체 재부팅

**쓰기와 검증이 완료되면 HMI를 `inactive`/runtime-masked 상태로 유지하고 사용자가 수동으로 헤드유닛을 전체 재부팅합니다.** 이 단계에서의 일시적인 검은 화면은 계획된 서비스 중지 상태이므로 실행 중 신버전 충돌로 오해해서는 안 됩니다.

전체 재부팅 대신 `systemctl restart vw-hmi.service`를 실행하지 마세요. 이전 단독 서비스 재시작에서는 신뢰할 수 있는 UI 복구 절차가 형성되지 않았으며, 이번 라운드는 전체 재부팅 경로를 통해 사용자 실차 확인을 받았습니다. 도구는 자동으로 `reboot`를 실행하지 않습니다.

단순 UI 종료가 아니라 실제 전체 재부팅인지 확인하려면 `/proc/sys/kernel/random/boot_id`가 재부팅 전과 다른지 및 시스템 uptime을 점검하면 됩니다. `/run`의 임시 mask는 시스템 재부팅과 함께 사라지므로 영구 mask로 바꾸지 마시고, 부팅 복구를 위해 출처가 확인되지 않은 설정을 삭제하지도 마세요.

부팅 후 사용자가 직접 점검할 항목:

1. UI와 터치 동작이 정상이며 주간/야간/자동 세 줄이 모두 보이는지.
2. 수동 주간 → AUTO 전환 시 메뉴가 AUTO를 유지하고, 실제 테마는 현재 전조등 상태에 따라 표시되는지.
3. AUTO 상태이면서 실제 주간일 때 → 수동 주간 선택 시 메뉴가 AUTO에서 빠져나오는지 (야간도 동일하게 점검).
4. AUTO 상태에서 조명 상태를 바꾸면 테마가 따라가고, 수동 모드도 여전히 능동적으로 선택할 수 있는지.
5. 메뉴를 닫았다 다시 열었을 때 선택 상태가 유지되는지. 또 한 번의 전체 재부팅 이후 저장 유지 여부는 별도로 기록해야 하며, 1회 부팅 통과를 전체 검증 완료로 간주해서는 안 됩니다.

이상이 발생하면 SSH로 롤백하시고 요행을 바라며 HMI 시작을 반복 트리거하지 마세요.

## 6. 원클릭 롤백

### 이번 라운드에 이미 설치된 차량의 원형 명령

아래 스크립트와 해당 차량의 백업이 존재하는 경우에만 사용하세요:

```sh
ssh root@10.173.189.1 'sh /data/vw-daynight-menu-20261123-clickfix/restore.sh'
```

이번에 업로드한 정적 도구를 호출해 해당 차량의 `before.jar`, 즉 직전 정상 버전 `9113535…42c85`를 복원하며 **전체 펌웨어 공장 초기화가 아닙니다**. 복구 후에도 HMI는 중지 상태로 유지되며 사용자의 수동 전체 재부팅이 필요합니다.

### 본 문서의 새 디렉터리 기준으로 설치한 차량

저장소의 복구 스크립트는 해당 차량의 백업 디렉터리와 도구 경로를 인자로 받습니다:

```sh
ssh root@10.173.189.1 \
  'sh /data/vw-daynight-new/restore.sh /data/vw-daynight-new /data/vw-daynight-new-upload/update'
```

스크립트는 runtime-mask 후 서비스 중지를 요청하며 최대 30초간 대기합니다. HMI가 멈추지 않으면 거부하며, 이후 도구가 다시 리더 부재·상태·레이블·해시를 대조한 뒤 해당 백업 디렉터리의 `before.jar`를 복원하고 마지막으로 `sync` 후 복구된 해시를 표시합니다. HMI를 시작하거나 기기를 재부팅하지 않습니다.

복구 후 수동 전체 재부팅을 진행하세요. 1회 성공 확인만으로 정리하지 말고 백업, manifest, 도구 및 스크립트를 보관하세요.

도구는 알 수 없는 상태를 덮어쓰지 않도록 현재 대상 해시가 해당 manifest의 후보 해시와 일치할 것을 요구합니다. 따라서 중복 복구, 다른 도구에 의한 수정, 부분 손상된 파일, 백업 누락, SSH 불가 또는 연속 재부팅 상태에서는 이 명령의 사용 가능 여부를 보장할 수 없으며, 무작정 덮어쓰는 대신 거부합니다. 이 경우 독립 콘솔/오프라인 복구가 필요하며 온라인 `cat` 덮어쓰기나 게이트 제거를 시도하지 마세요.
