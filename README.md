# Tactical Commanders R · 简体中文单位名称对照表

[![XLSX 미리보기 · 第 37–40 号单位名称对照，点击查看全部 53 项](build-27498553/xlsx-preview.webp)](build-27498553/image.webp)

**중국어 간체 유닛 명칭 제안** · Playtest Build `27498553` · 작성자 / 作者 **Expired**

AI 모델 **GPT-6.3-Astra**를 사용해 공개 웹 자료와 게임 내 스크린샷을 바탕으로 유닛 53종의 명칭 대조표를 작성했습니다. 중국어 간체 명칭은 플레이어 **Expired**(게임 내 ID)가 직접 검토하고 교정했습니다.

**49종은 명칭 변경을, 4종은 현행 명칭 유지를 제안합니다.** 개발팀에서 검토 후 확정하신 명칭을 용어집에 반영해 주시면 좋겠습니다. 이는 Discord와 게임 내 자동 번역의 정확도와 일관성을 높이는 데 도움이 될 수 있습니다.

本表使用 AI 模型 **GPT-6.3-Astra**，根据公开网络资料和游戏内截图整理生成，收录 53 个单位。简体中文名称由玩家（游戏 ID：**Expired**）校对。

**建议修改 49 个单位的名称，保留其余 4 个单位的现译。** 建议开发团队将确认后的名称纳入术语表，有助于提高 Discord 和游戏内自动翻译的准确性与一致性。

| 용도 / 用途 | 한국어 | 简体中文 |
| --- | --- | --- |
| GitHub에서 바로 보기 · 在线查看 | [CSV 표](build-27498553/TCR-units-ko.csv) | [CSV 对照表](build-27498553/TCR-units-zh-CN.csv) |
| 이미지로 비교하기 · 看图对照现译与建议名 | [Excel 다운로드](build-27498553/TCR-units-ko.xlsx?raw=1) | [下载 Excel](build-27498553/TCR-units-zh-CN.xlsx?raw=1) |
| 미국 SG 영문명 대조 · 对照美服 SG 英文名 | [한중 공용 PDF 보기](build-27498553/TCR-Unit-Names-KO-zhCN-SG.pdf) · 간체는 제안명만 수록 | [查看中韩双语 PDF](build-27498553/TCR-Unit-Names-KO-zhCN-SG.pdf) · 简中仅列建议名 |

[**units.json**](build-27498553/units.json) · AI 및 번역 도구용 데이터 / AI 与本地化工具用数据

<details>
<summary><strong>For AI agents and localization tools / AI Agent 使用说明</strong></summary>

Use [units.json](build-27498553/units.json) for automated review. It contains the same 53 units as the [Korean CSV](build-27498553/TCR-units-ko.csv), the source table for this build. The [Chinese CSV](build-27498553/TCR-units-zh-CN.csv) localizes the headers and category labels. Both CSVs use UTF-8 with a BOM. The JSON uses UTF-8 without a BOM.

The root fields are `game`, `build` (string), `language` (`zh-CN`), `author` (`Expired`), `status` (`community_proposal`) and `units` (array). Each object in `units` maps to one CSV row.

| CSV | JSON field | Meaning |
| --- | --- | --- |
| A | `index` | Integer row number for this build only. The game’s internal unit IDs are unknown. |
| B | `category` | `infantry` (보병), `tank` (전차), `air` (비행) or `special` (특수) |
| C | `name_ko` | Korean name observed in the client, or `null` for an unverified name (blank in CSV) |
| D | `name_zh_cn_current` | Simplified Chinese name shown in Playtest Build `27498553` |
| E | `name_zh_cn_proposed` | Player-reviewed suggestion for the same unit |

**Review workflow**

1. Check the build. Match the exact Korean name and category, then cross-check the current Chinese name. Keep base units and `-II` variants separate even when they share an image.
2. Keep missing, ambiguous and conflicting matches in the review queue. Never drop or merge them automatically. For entry 8, `name_ko` is `null`. Use `category` and `name_zh_cn_current` to locate it for manual review.
3. Compare `name_zh_cn_current` with `name_zh_cn_proposed` across all 53 entries, including entry 8. Expect 49 proposed changes and 4 unchanged names. Use only developer-approved names in game and Discord glossaries.

**Differences from the ChogaSoft archive**

- Entry 37 uses the client spelling `화이어아글`. The archive spells it `화이어이글`.
- Entry 53 (`펠리우스`) is `special` in Playtest Build `27498553` and `air` in the historical archive. Keep the client category for this build and flag the difference when matching across versions.

</details>

## 주요 예시 / 对照示例

| 번호 / 序号 | 한국어 / 韩文名 | 현재 명칭 / 测试版简中名 | 제안명 / 建议简中名 |
| ---: | --- | --- | --- |
| 4 | 바즈노이드 | 巴兹机甲 | **大力神** |
| 14 | 스나이퍼 | 狙击手 | 狙击手 |
| 18 | 골리앗 | 歌利亚 | **挑战者** |
| 51 | 벙크노이드 | 堡垒机甲 | **碉堡车** |

## 전체 목록 / 完整对照表

병과별 목록을 펼치면 전체 유닛을 볼 수 있습니다. **굵은 글씨**는 변경을 제안한 명칭입니다. 번호는 빌드 `27498553` 자료에서 각 항목을 찾기 위한 것입니다. 기본형과 II형 15쌍은 이미지를 공유하므로 각 명칭이 어느 유닛에 해당하는지 확인해 주시면 감사하겠습니다.

点击兵种分类展开列表。**粗体**表示建议改名，序号仅用于定位 Build `27498553` 的记录。共有 15 对基础型与 II 型共用缩略图，请结合韩文名和型号核对。

<details>
<summary>보병 / 步兵　1–18</summary>

| 번호 / 序号 | 한국어 / 韩文名 | 현재 명칭 / 测试版简中名 | 제안명 / 建议简中名 |
| ---: | --- | --- | --- |
| 1 | 레일건너 | 轨道炮手 | **装甲掷弹兵** |
| 2 | 휴머노이드 | 人形机甲 | **火蝠** |
| 3 | 휴머노이드-II | 人形机甲-II | **狂热者** |
| 4 | 바즈노이드 | 巴兹机甲 | **大力神** |
| 5 | 트윈발칸 | 双联火神炮 | **机枪兵** |
| 6 | 트윈발칸-II | 双联火神炮-II | **漫步者** |
| 7 | 틸라노이드 | 暴龙机甲 | **毁灭者** |
| 8 | 미확인 / 待核实 | 外骨骼机甲 | **潜伏者** |
| 9 | 자이안트 | 巨人 | **角斗士** |
| 10 | 자이안트-II | 巨人-II | **狂战士** |
| 11 | 블레이더 | 剑刃者 | **刀锋战士** |
| 12 | 팬텀 | 幻影 | **魅影** |
| 13 | 팬텀-II | 幻影-II | **鬼影** |
| 14 | 스나이퍼 | 狙击手 | 狙击手 |
| 15 | GTA로켓런쳐 | GTA火箭发射器 | **导弹兵** |
| 16 | GTA로켓런쳐-II | GTA火箭发射器-II | **毒刺** |
| 17 | 샤크 | 鲨鱼 | **守护神** |
| 18 | 골리앗 | 歌利亚 | **挑战者** |

</details>

<details>
<summary>전차 / 坦克　19–31</summary>

| 번호 / 序号 | 한국어 / 韩文名 | 현재 명칭 / 测试版简中名 | 제안명 / 建议简中名 |
| ---: | --- | --- | --- |
| 19 | 라이트바이크 | 轻型摩托 | **摩托车** |
| 20 | 라이트바이크-II | 轻型摩托-II | **追踪者** |
| 21 | 호버레이드 | 悬浮突袭者 | **地狱犬** |
| 22 | 라이트캐논탱크 | 轻型加农炮坦克 | **轻战车** |
| 23 | 라이트캐논탱크-II | 轻型加农炮坦克-II | **装甲车** |
| 24 | 미디움탱크 | 中型坦克 | **移动要塞** |
| 25 | 헤비탱크 | 重型坦克 | **惩戒者** |
| 26 | 아틸러리 | 火炮 | **自走炮** |
| 27 | 아틸러리-II | 火炮-II | **加农炮** |
| 28 | 토르 | 索尔 | **雷霆** |
| 29 | 듀크 | 杜克 | **公爵** |
| 30 | 듀크-II | 杜克-II | **流星** |
| 31 | 스푸키듀크 | 幽灵杜克 | **飞火** |

</details>

<details>
<summary>비행 / 飞行单位　32–41</summary>

| 번호 / 序号 | 한국어 / 韩文名 | 현재 명칭 / 测试版简中名 | 제안명 / 建议简中名 |
| ---: | --- | --- | --- |
| 32 | 자낙 | 扎纳克 | **轰炸机** |
| 33 | 자낙-II | 扎纳克-II | **强袭机** |
| 34 | 엘롬브레 | 埃尔翁布雷 | **远程轰炸机** |
| 35 | 엑소리온 | 埃克索里昂 | **歼击机** |
| 36 | 엑소리온-II | 埃克索里昂-II | **疾风** |
| 37 | 화이어아글 | 火焰雄鹰 | **火凤凰** |
| 38 | 에어로파이터 | 空战机 | 空战机 |
| 39 | 오리온 | 猎户 | **战斗机** |
| 40 | 오리온-II | 猎户-II | **夜鹰** |
| 41 | 익스큐터 | 处决者 | **执法者** |

</details>

<details>
<summary>특수 / 特殊单位　42–53</summary>

| 번호 / 序号 | 한국어 / 韩文名 | 현재 명칭 / 测试版简中名 | 제안명 / 建议简中名 |
| ---: | --- | --- | --- |
| 42 | 레이더스쿼드 | 雷达小队 | **雷达** |
| 43 | 메딕 | 医疗兵 | 医疗兵 |
| 44 | 메딕-II | 医疗兵-II | **战地医生** |
| 45 | 봄스쿼드 | 爆破小队 | **地雷兵** |
| 46 | 봄스쿼드-II | 爆破小队-II | **炸弹专家** |
| 47 | 리페리어 | 维修者 | **修理者** |
| 48 | 리페리어-II | 维修者-II | **工程师** |
| 49 | 힐제너레이터 | 治疗发生器 | **野战医院** |
| 50 | 레인저 | 游骑兵 | **生化兵** |
| 51 | 벙크노이드 | 堡垒机甲 | **碉堡车** |
| 52 | 드롭쉽 | 运输机 | 运输机 |
| 53 | 펠리우스 | 佩利乌斯 | **空雷机** |

</details>

## 개발팀에 드리는 제안

중국 본토에서 《破碎银河系》를 즐기던 유저들이 익숙한 이름으로 유닛을 알아볼 수 있도록, 샨다(盛大) 서비스 당시의 중국어 간체 명칭을 참고했습니다. 당시 자료와 기존 유저들의 기억, 현존하는 클라이언트 기록을 대조했으나 일부 명칭과 대응 관계는 추가 확인이 필요합니다.

- **8번** · 테스트 빌드의 한국어 명칭은 아직 확인하지 못해 CSV에서는 빈칸으로, JSON에서는 `null`로 표시했습니다. PDF에서 별표로 표시한 ‘엑소노이드’는 [ChogaSoft 아카이브](https://archive.chogasoft.com/#vol2/unit-32)에 나온 명칭입니다.
- **37번** · 테스트 빌드의 ‘화이어아글’을 그대로 기록했습니다. [ChogaSoft 아카이브](https://archive.chogasoft.com/#vol2/unit-53)에는 ‘화이어이글’로 표기됩니다.

검토 후 확정된 명칭을 게임과 공식 공지, Discord에서 일관되게 사용해 주시면 좋겠습니다. 정정할 내용이 있다면 GitHub Issues에 빌드 번호, 표의 번호, 제안명과 근거를 남겨 주세요.

## 给开发团队的说明

建议名参考中国大陆盛大服《破碎银河系》历史单位简体中文名称，结合当年资料、老玩家回忆和现存客户端记录整理。部分旧名及其对应关系仍待核实。

- **第 8 号** · 测试版韩文名尚未核实，CSV 留空，JSON 中为 `null`。PDF 标星的“엑소노이드”取自 [ChogaSoft 历史档案](https://archive.chogasoft.com/#vol2/unit-32)。
- **第 37 号** · 保留测试版实测拼写“화이어아글”。[ChogaSoft 历史档案](https://archive.chogasoft.com/#vol2/unit-53)写作“화이어이글”。

希望开发团队在游戏、官方公告和 Discord 中统一使用审核确认后的名称。欢迎通过 GitHub Issues 提交勘误，请注明 Build、表中序号、建议名称和依据。

## 출처 / 资料来源

- **Tactical Commanders R** · Playtest Build `27498553` 게임 화면 / 游戏内界面记录
- **《破碎银河系》** · [2004년 중국 본토 서버 업데이트 공지 / 2004 年国服更新公告](https://games.sina.com.cn/newgames/2004/06/062928930.shtml) · 서비스 이력 참고 / 版本背景
- **[ChogaSoft Archive Vol. 2](https://archive.chogasoft.com/#vol2)** · 유닛 이미지와 당시 한국어 명칭 / 单位缩略图与历史韩文名
  - XLSX와 PDF의 아카이브 표기는 이 자료를 가리킵니다. / XLSX 和 PDF 脚注中的档案名称指此处的 ChogaSoft 历史档案。
- **[Shattered Galaxy](https://www.sgalaxy.com/)** · 동일 모델의 미국판 기본 명칭 / 美服同模型基础名称

자료 정리 및 번역 제안 / 整理与译名建议 **Expired**

이 저장소는 비영리 목적으로 정리한 커뮤니티 번역 제안 자료입니다. 게임 이미지와 상표에 대한 권리는 각 권리자에게 있습니다. 유닛 이미지는 명칭을 대조하고 유닛을 식별하기 위해 사용했습니다. 권리자께서 GitHub Issues를 통해 요청해 주시면 해당 이미지를 삭제하거나 관련 자료를 수정하겠습니다.

本仓库为非商业性质的社区翻译建议资料。游戏图片和商标归各自权利人所有。单位图片仅用于名称对照和单位辨认。如需移除图片或修改相关资料，权利方可通过 GitHub Issues 联系作者，作者将配合处理。
