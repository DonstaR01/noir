SIN AND ORDER v0.12 / 인물 사진 추가 방법

이 폴더에 아래 이름으로 WebP 이미지를 넣으면 사이트에 자동 표시됩니다.
마피아: mafia-01.webp, mafia-02.webp, mafia-03.webp
탐정: detective-01.webp, detective-02.webp, detective-03.webp
경찰: police-01.webp, police-02.webp, police-03.webp
01은 각 세력의 우두머리 슬롯입니다. 사진이 없으면 임시 실루엣이 표시됩니다.
권장 비율 2:3 또는 3:4. 얼굴이 사진 중앙보다 약간 위에 오도록 권장합니다.

index.html에서 CHARACTER DATA 또는 const personnel 검색.
name: 이름, role: 직책, age: 나이, specialty: 특기, bio: 인물 소개.
image: 목록용 사진 경로. portrait: 상세용 별도 사진 경로(비우면 목록 이미지 재사용).
position: 이미지 크롭 중심 (예: '50% 25%').
예: {name:'Ashley', role:'Director', image:'assets/characters/detective-01.webp', portrait:'', age:'', specialty:'', bio:'', position:'50% 32%'}
다른 이미지 형식은 image/portrait 경로의 확장자를 수정하면 됩니다.
파일 이름은 대소문자를 정확히 맞추세요.
단독 HTML 버전도 HTML 옆 assets/characters 폴더를 만들어 같은 방법으로 추가할 수 있습니다.


v0.14 — BLACK CROWN
01 Boss / 02 information lead / 03 action lead (image mapping only; names and roles remain unregistered).
mafia-01.webp through mafia-03.webp: selection images.
mafia-01-portrait.webp through mafia-03-portrait.webp: profile images.
All six are original-size RGB WebP with non-image RIFF chunks and alpha removed; decoded RGB unchanged.
position, mobilePosition, landscapePosition define independent cover crop anchors.
Standalone HTML embeds these six assets.


v0.15 — HOLLOWAY / ASHPORT
01 leader, 02 second member, 03 third member. Each selection and -portrait.webp pair follows the supplied image order. All 12 added assets retain decoded RGB and original 832 × 1216 size, with ancillary chunks and alpha removed. Standalone embeds all 18 portraits.
