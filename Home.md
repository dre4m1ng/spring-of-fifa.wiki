# (24.2.22) 수정중  

# DS의 목표
게임 정보 분석 및 제공
우리의 주요 목표는 사용자에게 유용한 게임 정보를 분석하고 제공하는 것입니다. 하지만 유저의 성향에 따라 정보에 대한 접근 방식이 다릅니다. 누군가는 왜 이런 데이터가 나왔는지를 깊게 탐구하려고 할 것이고, 누군가는 가볍게 결론만 취하고 넘어갈 것 입니다.  
따라서, 저희는 가볍게 얻기 쉬운 정보와, 깊은 탐구를 통해 얻은 정보를 구별하여 제공하는 것이 옳다고 판단했습니다.  

가볍게 얻기 쉬운 정보는 예를들어
슈팅당 골의 숫자가 많은 선수  
특정 슈팅(헤딩, 로밍슛 등등)에 능한 선수  
등이 있을 수 있습니다. 단순하게, 골을 넣기 위해선 슈팅당 골이 높은 선수를 쓰기 좋죠. 또한 내가 헤딩을 많이 쓰는 전술을 쓴다면, 헤딩 지표가 좋은 선수를 고르는 게 좋겠다고 이해하기 쉽죠.  

조금 어려운 정보는  
더 많은 데이터를 종합해서 AI 모델을 돌리거나, 이해할 순 없지만, 특정 선수와 특정 전술 등을 썼을 때 승률이 높은 조합을 제공하는 것입니다. 정보 제공은 하되 해석은 유저에게 맡기는 것이겠지요.

일단 EDA를 통해서 제공할 데이터를 최대한 나열하는 것을 목표로 합니다.

그리고 이렇게 얻은 데이터를 사용자에게 제공하는 방법은  
1.op.gg나 롤체지지, tactics.tools 같은 통계 제공 사이트 같이 사용자에게 최대한 많은 정보 제공.
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/6a35f00f-14a3-4f91-8b71-1a18178dde5f)
(예시 : tactics.tools 중요성이 거의 없는 데이터도 있지만 일단 제공해서 사용자가 고르게 합니다.)  

2.'현재' 사용자의 데이터를 '실시간' 분석하고 데이터를 제공.
(현재 전술이나, 선수 구성을 했을 시 승률 분석이나, 전술 변경을 추천합니다. AI모델을 통해 예측한 결과를 출력할까 고민중입니다.)


당연히 게임사에서 게임 속 모든 데이터를 제공하진 않기 때문에, 제공 받는 데이터에 대해서 가볍게 살펴보고 무엇을 얻어낼 수 있을 지를 다루도록 하겠습니다.  

# Data 종류
프로젝트 기간 중에 다루고자 하는 데이터는

a.유저들의 경기 데이터(matchInfo) - 사용한 선수의 종류, 기록 데이터도 포함 되어 있습니다.  
b.선수 능력치 데이터  
c.선수 이적시장 가격 데이터  
d.팀&개인 전술 데이터  
e.팀 시너지(?) 데이터

입니다.
현재 넥슨에서 API로 제공 받는 데이터는 a.(matchInfo)이고, 나머지 b.c.d.e.데이터는 어떻게 얻을 수 있을 지 DE 분들이 고민하고 계십니다.  
(b.)데이터는 이미 다루는 싸이트들이 있어서, 저희도 얻을 수 있을 것 같은데 (c.)(d.)(e.)의 경우는 알아봐야 합니다.

아래에서 데이터의 종류별로 설명을 하겠습니다.

## 경기 데이터(matchInfo)

자세한 정보는 넥슨 API 제공 홈페이지에서 확인하실 수 있습니다.(https://openapi.nexon.com/game/fconline/?id=15)

match Data
일단 저희 서버에 json 형식으로 159098경기 분량이 올라와있습니다.  

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/1d0e507f-2f5a-4c2f-bdc7-4ec7bbdcdfc3)

사실 명칭이 애매한데, 서버엔 match_info_1 이렇게 올라와있고, api 홈페이지엔 matchdetail이라고 되어 있지만, 이 데이터 안에 matchdetail이라는 컬럼으로 또 존재해서 이름 붙이기 애매하네요. 그냥 raw 데이터라고 생각해주시면 되겠습니다.

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/ff10308a-838c-4121-97ff-32c7c534244a)

- matchid는 경기에 대한 고유 식별자인데, 경기는 두 명이 같이 하기 때문에 동일한 matchid는 2개가 존재합니다.
- matchDate는 경기를 한 시간
- matchType는 경기의 종류인데, 50은 공식경기입니다. 저희는 공식경기만 다룰 예정이기 때문에 50만 다룬다고 아시면 됩니다.
(30 : 리그 친선, 40 : 클래식 1on1, 50 : 공식경기, 52 : 감독모드, 60 : 공식 친선, 204 : 볼타 친선, 214 : 볼타 공식, 224 : 볼타 AI대전, 234 : 볼타 커스텀)
- matchinfo에는 경기에 대한 상세 정보가 들어있습니다. 아래에서 이어서 다루겠습니다. DE분들이 matchinfo를 빼서 제공해주실 수도 있지만, 그냥 저희가 빼서 써도 됩니다.


### matchinfo
현재로썬 데이터를 matchinfo / shootdetail / palyer라는 큰 틀에서 따로 다룰 예정입니다. 각각 어떤 데이터인지는 아래에서 설명하겠습니다.  

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/bdfa25f7-503f-4079-b5bb-3eb429bb3969)  
8개의 컬럼이 있는데, 또 딕셔너리 형태로 세부정보를 가지고 있습니다.
ouid : 유저 고유 ID
nickname : 닉네임
matchDetail : 경기 자체에 대한 기본 정보입니다. 승패나 반칙이나 점유율 등이 기록되어 있습니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/8479e3f9-4b74-4141-b4b4-1af1e3aa2ee6)  

shoot : 슈팅 관련된 기본 지표  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/4843b700-f06f-4085-8fd3-3ffcb6ee3ebe)  

shootDetail : 경기에서 나온 슈팅 각각에 대한 세부 지표입니다. 어떤 선수가 어떤 종류의 슈팅을, 어느 위치에서 했는지 알 수 있습니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/b9e2ae55-0ae2-4384-809d-67214560a109)  

pass : 패스 관련된 기본 지표  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/1e9b4647-5021-48b7-8094-699b2e09e413)  

defence : 수비 관련 기본 지표  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/0d2aaeed-0297-4997-ae76-f9ed9ce8cdf1)  

player : 경기에 나온 모든 선수에 대한 개인별 지표입니다. 슛 관련 세부 지표와 마찬가지로 여러개의 딕셔너리로 구성되어 있습니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/62caefec-49e6-4aa2-bafc-4b45cc346b7f)  

### matchinfo EDA  
(shootDetail과 player는 데이터가 너무 많아서 따로 다루겠습니다.)  

결측치 : 간혹 튕기거나, 바로 나가는 경우와 같이 경기가 성립하지 않은 경우가 있곤 합니다. 그런 결측치는 제외했습니다.(제외하면 157090경기)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/6a9a4848-5782-47a0-a313-a80cafa9aea4)  

matchEndType(경기종료타입) : 경기 중에 나가거나 비정상적인 경기가 있곤 합니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/9cbaf840-04d5-47d3-b76d-199e3388cdd3)  
비율이 꽤 되기 때문에 유지할 지, 제외할 지 논의가 필요합니다.  

아, 사실 먼저 해야 하는건데, 중복데이터가 있습니다. 중복 없애면 절반이 사라지는 걸 봐선 불러올 때 뭔가 중복해서 가져왔나봅니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/f19d5411-69df-4c12-ba9a-0bb1a041ccf2)  

controller(패드냐 키보드냐)  
이전에 최상위 랭커 소규모 데이터(806경기)로 EDA 했을 때는, 패드(699)가 키보드(107)보다 훨씬 많기도 했고, 패드 사용자의 승률(53%)이 키보드 사용자의 승률(18%)보다 높았습니다.  
8만개 데이터로 다시 확인해봤는데요.(즉, 더 낮은 랭킹까지 종합한 결과)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/3ad9b2cc-9e2f-480a-982e-929a652916e7)  
일단 키보드 사용자의 비율이 많이 올라갔습니다. 다만 승률부분은  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/7f1af580-966a-42a1-8a9b-2649dbda3649)  
패드 사용자가 미세하게 우위를 점하고 있습니다.  
물론 통계는 잘 모르지만, 큰 수의 법칙! 뭐 이런 걸 토대로 7% 차이면 유의미한 차이라고도 할 수 있을 것 같습니다만....  

AI모델을 써서 피쳐별 중요도를 판단해봅시다.  
(로지스틱회귀모델, 디시전트리, 랜덤포레스트, SVC, XGB로 분석을 해봅시다)  
그런데, matchInfo 데이터에는 승리와 직접적인 컬럼이 많이 있어서 제외하고 분석해야 합니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/df4e30de-f724-467a-85ff-c82dd71ba5c5)  
데이터를 6:2:2(train:valid:test)로 나눈 후에, 기본 AI 모델에 그냥 돌려보면  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/b0f195ff-f1ea-4787-80c5-4f5c845dbb1f)  
대략 65% 정도로 승률 예측을 해내고 있습니다.  
이 중에서 그냥 왠지 마음이 가는 XGB를 튜닝해서 성능 개선을 시켜봅시다. 옵튜나를 돌립시다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/a579431d-4735-4359-b48b-59c12c1f9538)  
그래도 혹시 모르니 test data로 확인 들어갑니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/6ca90c45-2e55-40b8-bdc4-1241b3caafea)  
망했읍니다. 즉, 하이퍼파라미터는 이제 큰 의미 없고 피쳐 엔지니어링을 해야 할 것 같습니다만.  
다르게 보자면 현재 피쳐들이 승패에 명확한 영향을 주는 피쳐는 없다고도 해석이 됩니다.  
나중에 shootDetail과 player 컬럼을 통합한 EDA 할 예정인데 그때 다시 살펴보겠습니다.  

하지만 아쉬우니 딥러닝도 돌려봅시다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/cac996a8-b533-4070-8b17-ed358dc3ab94)  
무난한 층을 쌓고, 드랍아웃도 좀 넣고, AdamW를 써서 학습해봅시다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/b17736e2-983c-4f70-91aa-b38aee5574e1)  
train data에서 이정도 성능이면 test 데이터는 망했습니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/906dcad5-7ca6-4430-9cb8-1c36ed0669e2)  
나쁜 예감은 틀리질 않습니다.  
경기 정보만을 활용한 EDA와 승률에 영향을 주는 정보에 대한 EDA는 이 정도 수준이라고 보입니다.  
이후 진행 될 shootDetail과 player 각각의 분석 이후, 통합해서 분석하는 과정을 거친다면 더 유용한 결과를 얻을 수 있으리라 기대해봅니다.  


### shootDetail


![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/a3e467ce-ade1-42a6-aa3d-d09d0e381452)
경기 중 발생한 슈팅 관련 데이터 입니다.
type은 슈팅의 종류



![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/d78cbe7b-3ca9-42d3-a500-b3a60fc4134f)




result는 득점 여부입니다. 유효 슈팅(1), 벗어난 슈팅(2), 골(3)
그 외 각 컬럼은 무엇을 의미하는 지는 아실 수 있을 것 같네요.
spIdType은 임대선수 여부인데, 비율이 높았습니다. 피파온라인에서 임대 선수는 보통 매우 좋은 선수를 짧은 기간 쓰는 걸 말하는 경우가 많아서, 좋은 선수를 공격선수로 사용한다는 말인가 생각해봅니다. 게임 유저에게 확인 할 사항입니다.


shootDetail EDA

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/06ecd425-f6e8-40d8-b89b-b842b7a9e2b0)
(슈팅 위치에 따른 벗어난 슛, 유효슛, 골)

골대와 가까울수록 골이 나올 확률이 높다는 뻔한 내용만 얻긴 했습니다만, 이 데이터들을 토대로 xG 값을 구하는 모델을 만들 수 있으리라 기대합니다.
xG는 슈팅에서 골에 대한 기댓값을 구하는 거라고 보시면 되는데, 현재 게임 내에선 xG값이 제공이 안 되는 것 같습니다.
따라서, 유저의 매치 정보가 업데이트 되면 이전 경기에서의 xG 값을 지난 경기 분석 내용으로 제공할 수 있을겁니다.

### 코너킥 분석  
모든 코너를 불러올 순 없지만, 어시스트 위치 데이터를 통해서 어느정도 코너킥 상황을 분석할 수 있습니다.  
다만 코너킥 좌표값이 명확한 게 아니라서 약간 범위를 두고 종합해야 합니다.  
코너킥을 통해서 골이 나왔을 경우가 약 200번 있었는데, 헤딩이 182. 감아차기가 14. 발리슛이 10. 일반 슛이 6회 있었습니다.  
그래서 헤딩을 먼저 분석해보면  
위쪽에서 찼을 경우 헤딩 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/e08a75af-c326-43b6-9638-882633faf7bc)  

아래쪽에서 찼을 경우 헤딩 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/c8380534-7bd7-41f3-98da-022f62192d9b)  

감아차기의 경우, 패널티박스 밖으로 공을 뺀 후 중거리 감아차기로 넣는 경우가 있다고 하더라고요(유튜브에서 봄) 그런 골 케이스라고 보입니다.  

위쪽에서 찼을 경우 감아차기 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/bfe9fcc5-b987-425f-a25f-f83f804d6928)

아래쪽에서 찼을 경우 감아차기 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/82d4a4c2-729b-4cd1-93db-8f3efb0e97a0)  

위쪽에서 찼을 경우 발리 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/ec7754ca-9964-4ec0-912e-2b3296fd25bc)  
가까운 포스트에서 골을 받은 후 바로 발리를 쏘는 패턴도 존재하는 것 같습니다.

아래쪽에서 찼을 경우 발리 골 위치 분포  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/2ddf24e6-fe83-473b-b448-59b452c82eeb)  


### player
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/19027ea3-7950-4d57-a970-d2bd3be2f0b0)
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/cec95b96-84c0-445d-aa7b-5aaefaf6e500)

시합에 뛴 선수들에 대한 데이터입니다.
spId는 시즌과 선수명의 결합이라 spid.json 파일과 season_data파일로 바꿔주셔야 보기 편합니다. 포지션도 숫자로 되어 있기 때문에 바꾸는 게 보기는 편합니다.

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/c95a41a7-92f5-4774-9ea1-8d224b814a83)

경기 내용에 대한 정보가 담겨 있기 때문에 선수id별로 groupby하면 선수별 통계를 낼 수 있습니다.(시즌은 다르게 계산한다고 해도, 카드의 강화등급도 다르게 볼 지는 협의가 필요합니다)

각각의 포지션 관련 슈팅,패스,헤딩경합 등의 통계를 내서 비교 할 순 있습니다.
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/66d9febe-d3d2-46ec-bc49-999e1da992cc)

단순 승률이 높았던 선수를 내림 차순 정렬할 수 있습니다.
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/bf23e09a-d81e-411e-aa2e-5f8f7f7c22bb)

### 포메이션 데이터 추출(ing)  
현재 정보에선 포메이션 데이터가 없습니다. 하지만 선수 정보에 포메이션 데이터가 있어서, 이걸로 포메이션을 찾을 수 있지 않을까. 시도 중입니다.

## 선수 능력치 데이터
## 선수 이적시장 가격 데이터
## 팀&개인 전술 데이터


# ★★추출 데이터★★


## 선수 경기 데이터  
컬럼들은  
spId | className | name | spPosition | spGrade | isWin | shoot | effectiveShoot | assist | goal | dribble | intercept | defending | passTry | passSuccess | dribbleTry | dribbleSuccess | ballPossesionTry | ballPossesionSuccess | aerialTry | aerialSuccess | blockTry | block | tackleTry | tackle | yellowCards | redCards | spRating
이렇게 있습니다. intercept는 성공률을 확인할 수 없어서 일단 제외했습니다. defending도 마찬가지고요. 그리고 골키퍼 관련 지표도 딱히 없어서 고민이 좀 있네요.  

### 포지션 별 통계 데이터  
RW를 윙어니까 미드필더로 봐야 할까요. 공격수로 봐야 할까요. 전 잘 모르겠습니다. CF와 ST의 차이는 무엇일까요. 흑흑 이것도 잘 모르겠습니다. 그래서 둘을 같은 포지션으로 놓고 공격수를 내림차순할지, 포지션이 다르니까 다르게 해야 할지 고민은 되네요. 하지만 일단 다르게 하는 게 맞겠죠. 선택은 유저가.  
그리고, 표본이 적은 선수도 있어서 보통 상위 1%나 5%를 추출하고 내림차순 했습니다.  
추출해낼 수 있는 지표는 슈팅,유효슈팅,골 관련. 패스 성공률, 드리블 성공률, 볼 소유권, 공중볼, 블록, 태클 입니다.  

### 공격수(ST)
공격수 포지션은 ST,LS,RS,RF,CF,LF가 있습니다. 공격수에서는 일단 슈팅 관련 지표와, 공중볼 경합 지표를 제공할 수 있습니다.  
일단 공격수는 슈팅관련 지표랑 공중볼 경합 지표를 뽑을 수 있습니다.

유효슈팅/전체슈팅(유효슈팅률)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/93e542b6-84f1-4103-bbad-d5831c95c1c9)  

골/전체슈팅
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/e3a14647-dcd2-40bc-8fbc-39cecab3cfa8)  

골/유효슈팅
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/30a01cff-c4ee-47e6-be13-310c62393694)  

공중볼 경합 성공률
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/72b43843-0587-4372-8ec2-0c5ea10c1a92)  

### 미드필더(CM)
미드필더는 많죠. 수미(RDM,LDM,CDM),중미(RCM,LCM,CM), 측면미드필더(RM,LM), 공미(RAM,LAM,CAM), 윙어(RW,LW).
패스 관련 지표는 패스, 드리블, 공중볼, 수비(블럭, 태클)지표를 출력할 수 있을 것 같습니다.

패스 성공률  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/922122a5-f989-4067-a539-57a9b1abbc66)

드리블 성공률(이건 성공률이 너무 높아서, 드리블 돌파가 아닌 그냥 공 몰고 가는 걸 의미하는 건가 싶기도 합니다)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/1013d7a4-7590-4209-8f4b-521d6a8e5a2b)

공중볼 경합  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/9590934b-6e91-48c3-9804-12f822917f91)

블록  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/03e4c986-3d16-4a09-9aa9-8e4999d0940c)

태클  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/6551557e-36b3-49ab-8ee9-2044cc45047d)

볼 소유권  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/897a4210-e7d8-41ab-88fb-fa064eb6fc67)

### 수비수(CB)  
수비수는 좀 적긴 하죠. 다만 윙백,사이드백은 전술에 따라 사용법이 달라서 지표를 다르게 제공할 필요가 있겠습니다.  
SW, RWB, RB, LB, LWB, RCB, CB, LCB.  
그런데 CB의 경우 RCB나 LCB가 있을 때만 활성화 되고, 2명의 CB는 안 됩니다(2명의 CB를 놓으려고 하면 SW로 변경됩디다)  
즉 CB는 3백에서의 가운데 센터백이라고 볼 수 잇을 것 같네요.  

공중볼 경합  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/0f060309-7807-4a86-aa5d-b6dc4222ea67)

블록  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/e41a6dea-5ff7-4ec8-a907-5e2037cba57d)

태클  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/e97e5e10-c4a0-48e3-9eae-1fd4df9f2e96)

볼 소유권  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/436a299a-0efd-4c05-bf8e-2416f2fbe055)


### 골키퍼(GK)  
아직 쓸만한 지표를 못 찾았습니다.


## 슈팅 데이터  
goalTime | x | y | type | result | spId | spGrade | spLevel | spIdType | assist | assistSpId | assistX | assistY | hitPost | inPenalty  
이런 값을 가지고 있습니다. 즉 어떤 선수가, 어느 시간에, 어떤 종류의 슛을 쏘았고 결과가 어떤지, 그리고 어시스트는 누구인지 알 수 있습니다.  

### 슈팅 종류별 지표  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/8326ba22-b0b7-4423-9725-bdced3aa59ff)  
finesse 슛은 흔히 ZD라고 불리는, 감아차기 슛입니다.  
플레어슛은 힐킥 등 잘 구현도 안 되는 슛이라고 합디다.  
가볍게 살펴 볼 때, 일반적인 슈팅보단 감아차기가 조금이라도 더 낫다고 할 수 있겠죠.  
라고 하고 싶었으나, 보통 ZD가 좋은 건 아니까요. 그냥 D를 했다면 너무 골이 명확해서 그냥 D를 한 건 아닐까 싶기도 하네요.  

그래서 슈팅별로 시각화를 했습니다.  

### 슈팅 종류별 시각화(EDA)  
일반적인 슈팅(골)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/3d7f4609-18a5-42fe-9e9e-21a6c2ac1ce1)  
일반적인 슈팅에서 골은 골대 바로 앞에서 했고요.

감아차기 슈팅(골)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/57c5b4ef-4dd0-41f1-8972-2e3fa4bb07ca)  
상대적으로 살짝 먼 거리에서 골이, 일반적인 슈팅보다 우위에 있다고 보여집니다.

헤딩(골)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/09480dfb-b6d1-48a4-9b65-391b37808f45)  
당연히 헤딩은 골대 가까운 곳에서 했고요. 굳이 상세히보면 골대 정면보다 포스트 쪽이 더 짙습니다.  

헤딩(유효슛)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/c75de0cc-d4dc-42c2-8373-b025d2440c45)  
정면에서 쏜 슈팅의 색이 짙습니다. 즉, 정면에서 헤딩을 하면 누군가에게 막힐 확률이 더 높습니다.  

발리슛(골)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/26c9848b-a782-424d-9c77-4a9082dec3c5)  
무난한 데이터입니다. 골대 가까이에서 잘 쏩시다.  

발리슛(유효슛)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/90b1fb09-9d38-44fe-a6d6-2bc49c20ab76)  
포스트쪽에서는 발리슛을 좀 자제하도록 합시다.  

발리슛(빗나간 슛)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/75ab54dd-5f05-4b6a-a90c-625c519db5de)  
이건 신기해서 가져왔는데요. 이유는 알 수 없지만, 아래쪽일수록 빗나간 비율이 높았습니다. 위나 아래나 같아보이는데 말이죠.  

프리킥(골)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/8088ffd4-ebe6-45ba-a3df-76b7be37572e)  
프리킥은 가운데가 좋나봅니다.  

### 슈팅 종류별 우수한 선수  
플레어슛이랑 바이시클킥은 표본이 너무 적어서 제외하고 갑니다.  
다만 표본이 적어서, 특정 유저의 데이터가 많이 반영되어 있을 수 있다고 생각합니다.  

일반슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/cee40f84-d997-4552-9aee-fd9819cedbf0)  

감아차기  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/4705720c-72c5-4d01-bc42-29d12b3932d5)  

헤딩  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/caa7e2f6-768f-40f1-b3cb-184f4a75caad)

로빙슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/30cfe66f-6caf-4f0c-9c5c-a5f33b9f3160)  

낮은슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/aa76b50a-e284-446c-9d97-3c43ae3b2a61)  

발리슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/8a3c9bd5-cf3a-4eed-9bff-e0208169b316)  

프리킥  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/91ff92cc-e427-4ff4-9dca-9ac1d6fa7adf)  

패널티킥  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/3d8c9b2e-5c47-4dbf-a71e-76d2bd2d5ca3)  

패널티킥(실패)  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/6021ade4-21cd-45cf-8b61-2a5d89a96a5d)  

무회전슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/861dc804-5b6d-4faf-9655-979f5a1b21aa)  

파워슛  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/4ce0f9ca-930f-4455-8f5f-9cf0c57ff3e5)  

### 슈팅 시간 데이터(★분석 필요)  
단순하게 시간만 기록한 줄 알았더니 뭔가 좀 복잡하게 해놨습니다.  
값은 0부터 50331850 까지 있습니다. 음?  
열심히 뜯어본 결과 총 4개 그룹으로 구별 가능합니다.  
1그룹(0부터 3245) - 64630개  
2그룹(약 150만부터 160만 사이) - 12228개  
3그룹(약 300만부터 350만 사이) - 339개  
4그룹(약 500만 이상) - 315개  

![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/cd04c01b-a015-424a-96d2-e6227d60b11f)  

3번과 4번 그룹은 왠지 각각 전반추가시간, 후반추가시간이라고 예상해봅니다.  
하지만 1번 그룹이 전체 경기라고 하면 2번 그룹이 애매해지고, 그렇다고 1번그룹이 전반이고, 2번그룹이 후반이라고 하면 슈팅 개수 차이가 너무 심합니다.  
아직 잘 모르겠네요. 넥슨 api 사이트에도 설명이 없어서 정 모르겠으면 고객센터 문의를 넣어야겠습니다.  
어쨌든, 만약 1번이 전체 경기를 의미한다고 하면, 경기 시작 직후에 슈팅이 많이 나오고, 중후반으로 갈수록 덜 나온다고 할 수 있겠습니다.  

골만 시각화해보기도 했는데, 슈팅과 큰 차이는 없었습니다.  
![image](https://github.com/dre4m1ng/spring-of-fifa/assets/125938272/3d3c3b64-93a8-4f10-8b28-8e1751de0faf)



## 경기 데이터

### 헤딩골과 승리 상관관계(ing)
### 포지션 별 패스 비중

