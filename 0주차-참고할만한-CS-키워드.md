# **농사경영 시뮬레이션 (Unity, C#) - 주요 개발 키워드**

## **1. 플레이어 시스템**
| 키워드 | 설명 |
|--------|------|
| `CharacterController2D` | 2D 환경에서 플레이어 이동 처리 |
| `Rigidbody2D` | 물리 기반 이동 (이동 및 충돌) |
| `Input.GetAxisRaw("Horizontal")` | 키보드 입력 처리 (좌우 이동) |
| `Input.GetAxisRaw("Vertical")` | 키보드 입력 처리 (좌우 이동) |
| `OnTriggerEnter2D(Collider2D collision)` | 플레이어와 오브젝트 간 상호작용 |
| `Animator` | 플레이어 애니메이션 (걷기, 농사짓기) |

## **2. 작물 시스템**
| 키워드 | 설명 |
|--------|------|
| `Crop.cs` | 작물 성장 및 수확 관리 |
| `Enum` 또는 `ScriptableObject` | 작물 데이터 저장 (성장 시간, 종류) |
| `Coroutine` 및 `WaitForSeconds` | 시간 경과에 따른 성장 처리 |
| `SpriteRenderer` | 작물 성장 단계별 스프라이트 변경 |

## **3. 인벤토리 시스템**
| 키워드 | 설명 |
|--------|------|
| `List<Item>` 또는 `Dictionary<string, int>` | 아이템 저장 및 관리 |
| `UI Canvas` | 인벤토리 UI 구현 |
| `Drag & Drop System` | 아이템 이동 및 사용 |

## **4. 시간 & 날씨 시스템**
| 키워드 | 설명 |
|--------|------|
| `DateTime` 또는 `float gameTime` | 게임 내 시간 관리 |
| `Coroutine` (`yield return new WaitForSeconds`) | 하루가 지나도록 구현 |
| `Random.Range()` | 날씨 랜덤화 (맑음, 비, 눈) |

## **5. 경제 & 상점 시스템**
| 키워드 | 설명 |
|--------|------|
| `ScriptableObject` | 아이템 및 작물 가격 저장 |
| `UI Button`과 `OnClick()` | 아이템 구매 및 판매 |
| `GoldManager` | 플레이어 골드 관리 |

## **6. NPC 시스템**
| 키워드 | 설명 |
|--------|------|
| `Dialogue System` | 대화 및 퀘스트 시스템 |
| `NavMeshAgent` | NPC 경로 찾기 및 이동 |
| `AnimationController` | NPC 애니메이션 |

## **7. 건물 & 확장 시스템**
| 키워드 | 설명 |
|--------|------|
| `Grid System` | 타일 기반 건물 배치 (`Tilemap`, `GridLayout`) |
| `Blueprint System` | 건설 UI 및 설치 관리 |
| `Save & Load System` | 게임 진행도 저장 (`PlayerPrefs`, `JSON`, `Binary`) |

## **8. 전투 시스템 (Combat System)**
| 키워드 | 설명 |
|--------|------|
| `Rigidbody2D` + `Physics2D.Raycast` | 근접 공격 판정 |
| `Weapon.cs` | 무기 클래스 (공격력, 범위, 속도 설정) |
| `Enemy.cs` | 적 AI 및 체력 시스템 |
| `Animator` | 공격 애니메이션 적용 |
| `Knockback Effect` | 적이 공격받았을 때 뒤로 밀려나는 효과 |
| `Loot System` | 적 처치 후 아이템 드롭 |
| `HealthManager` | 플레이어 및 적 체력 관리 |
| `Damage System` | 무기 및 적의 공격 처리 (`TakeDamage()`) |



## **9. 코루틴 ((IEnumerator))**
| 일반 함수                         | 코루틴 (IEnumerator)                                   |
| --------------------------------- | ------------------------------------------------------ |
| 호출하면 즉시 실행 완료됨         | 호출하면 프레임마다 나눠서 실행됨                         |
| yield 사용 불가                   | yield return으로 실행 타이밍 제어 가능                   |
| 시간 지연 불가                     | yield return new WaitForSeconds(...) 등으로 시간 지연 가능 |
| 반복/루프가 한 프레임에 다 처리됨   | 반복/루프가 여러 프레임에 걸쳐 처리 가능                  |


---

