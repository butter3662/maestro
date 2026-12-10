# Maestro — 틀린 단원을 찾아라

오케스트라 연주를 들으면서 미묘하게 틀리게 연주하는 단원을 찾아내는 웹 게임.

- **찾기**: 음정·박자·셈여림·입장 미스를 낸 단원을 탭하면 보너스. 음정은 쉬움 반음·보통 반의 반음·어려움 반의 반의 반음, 박자는 쉬움 반 박·보통 반의 반 박·어려움 반의 반의 반 박 어긋난다.
- **보너스**: Δt ≤ 0.2초면 B = B<sub>0</sub>·k (만점), 그 뒤로는 B = B<sub>0</sub>·k·(1 − (Δt − 0.2)/(T − 0.2))². Δt는 틀린 소리가 처음 난 뒤 지적까지 걸린 시간(초), T는 난이도별 적발 제한 시간(초), B<sub>0</sub>는 실수 종류별 기본 점수, k는 난이도 배율이다. 0.2초는 사람의 반응 시간을 감안한 여유다.
- **점수**: S = ΣB<sub>i</sub> − n<sub>f</sub>·P (B<sub>i</sub>: 적발 보너스, n<sub>f</sub>: 오지적 횟수, P: 오지적 감점)
- **곡 (20곡)**: 일반 16곡(녹턴 Op.9 No.2 포함) + 👑 보스 4곡(쇼팽 혁명 에튀드·에튀드 Op.10 No.1·흑건, 베토벤 월광 소나타 3악장). 일반 곡: 환희의 송가, 엘리제를 위하여, 사계 「봄」, 아이네 클라이네 나흐트무지크, 카논, 터키 행진곡, 백조의 호수, 꽃의 왈츠, 아름답고 푸른 도나우, 캉캉, 헝가리 무곡 5번, 산왕의 궁전에서, 아침 기분, 신세계 교향곡 2악장, 죽음의 무도 — 모두 저작권이 끝난 곡. 선율은 flutetunes.com 공개 플루트 악보로 음을 확인했고 화성·반주는 게임용으로 단순화했다.
- **난이도**: 쉬움 3명 / 보통 5명 / 어려움 11명
- **공간 음향**: 이어폰 착용 시 HRTF 3D 배치

단일 파일(`index.html`)로 동작하며 외부 라이브러리가 없다.

## 소리 출처

- 악기 녹음 샘플: FluidR3 GM 사운드폰트(Frank Wen), github.com/gleitz/midi-js-soundfonts 의 mp3 변환본, CC BY 3.0. 3반음마다 하나씩 골라 `samples/`에 두었다.

## 악보 출처
- 일반 곡 선율: flutetunes.com 공개 플루트 악보로 음을 확인, 반주·화성은 게임용 편곡.
- 보스곡: [Mutopia Project](https://www.mutopiaproject.org) LilyPond 소스의 음을 파서로 읽어 사용.
  - 쇼팽 에튀드 Op.10 No.1·5·12 — Roland Goretzki 조판, 퍼블릭 도메인
  - 리스트 라 캄파넬라(앞 20마디) — pianoclassics.net 퍼블릭 도메인 악보(MuseScore PDF)에서 음 위치를 읽어 변환
  - 베토벤 운명 1악장(피아노 편곡)·비창 3악장, 브람스 자장가, 쇼팽 강아지 왈츠·즉흥환상곡, 슈베르트 송어·마왕, 모차르트 작은 별 변주곡(기타 2중주 편곡), 드뷔시 달빛 — Mutopia Project, 퍼블릭 도메인
  - 파가니니 카프리스 24번 — Samuel Rummel 조판, CC BY-SA 4.0
  - 멘델스존 결혼 행진곡 — Alexander Brock 조판, CC BY-SA 4.0
  - 비제 카르멘 전주곡 — Alex O'S 조판, CC BY-SA 2.5
  - 림스키코르사코프 왕벌의 비행, 슈베르트·리스트 세레나데, 비제 하바네라 — pianoclassics.net 퍼블릭 도메인 악보(MuseScore PDF)에서 음 위치를 읽어 변환
  - 쇼팽 겨울바람 — Knute Snortum 조판(github.com/ksnortum/chopin-opus-25), CC BY-SA 4.0
  - 차이콥스키 사탕요정의 춤 — github.com/neonscribe/lilypond-lead-sheets 리드시트(Unlicense)의 선율·화음 기호로 반주 생성
  - 헨델 「메시아」 할렐루야 — Joshua Koo 조판, 퍼블릭 도메인
  - 바흐 관현악 모음곡 3번 Air(G선상의 아리아) — jeff covey 조판, CC BY-SA 3.0
  - 바흐 무반주 첼로 모음곡 1번 전주곡 — Andreas Scherer 조판, 퍼블릭 도메인
  - 베토벤 월광 소나타 3악장 — Chris Sawer, Stewart Holmes 조판, CC BY-SA 2.5 (이 곡 데이터는 같은 조건으로 배포)
