- `LINKONLY`: 링크만 허용. 주로 소식을 전하는 게시판에 적합. 이런 게시판은 주로 소셜 큐레이션을 목적으로 한다. `DISCUSSION_ALLOWED` 대신 `LINKONLY`를 선택하는 서비스는 주로 다음의 특징을 가진다. 웹페이지 링크에 대한 공유만으로도 충분히 게시판 본연의 의미를 가지거나, 대화를 허용했을 경우 파국으로 치닫을 우려가 있거나.
- `DISCUSSION_ALLOWED`: `LINKONLY`와 유사하나 간혹 대화 혹은 메가 쓰레드를 통한 정리 수준만 허용.
- `DISCUSSION_ENCOURAGED`: 웹페이지 링크에 대한 큐레이션만이 아니라, 대화를 권장하는 등 '커뮤니티로서의 게시판'을 추구한다.
- `TEXTONLY`: 질의응답, 대화 등을 목표로 하는 게시판에 적합하다. 특히 질의응답만을 목적으로하거나 정보를 공유하더라도 반드시 대화를 전제로한 의사표현을 강제하고 싶을 때는 `DISCUSSION_ENCOURAGED` 보다는 `TEXTONLY`를 고려할 수 있다. 즉 유용한 링크에대한 공유가 해당 게시판의 일차 목표가 아님을 명시적으로 밝히고 싶을 때 적합하다.

## 일차적 제안의 근거 및 논의점

- 가령 음악 게시판에 스트리밍 링크를 중심으로 운영하고 싶은데 가끔씩은 좋은 글 포스트를 허용하고 싶다고 하자. 이 경우 잡담게시판화되는 것을 우려해서 그냥 링크만 올리게 강제하는 것을 생각할 수 있다. 하지만 링크를 올린다고해서 질이 높아지는 것은 아니다. 링크를 이용한 잡담도 가능하다. 결국 제대로 운영된다는 가정하에 운영원칙을 정하는 것이 옳다고 생각한다. 즉 이런 경우에 대해서는 `LINKONLY`가 아니라 `DISCUSSION_ALLOWED`가 합당하다고 생각한다.
- 영문으로 정해야 하니 서비스 추가시 설명란을 “한글 제목: 설명”으로 분리해서 사용하도록 권하자.
- `technology`의 하위, 가령 아이폰등은 관리 비용문제로 제외했다. 필요하면 만들도록 하자.
- 너무 욕심내지 말고 정도로 가자. [best-subreddits-2014 ](http://mashable.com/2014/12/06/best-subreddits-2014/)에서 보듯 멋진 게시판이란 우리가 제시하는 게시판과는 별개이다. 그러니 전체를 커버하는 일차 분류를 중심으로 우리는 씨만 뿌리자. 그러나 [인기 순위](http://redditlist.com)는 고려해야 한다. 즉 설령 그것을 잘 포괄하는 일차 분류가 존재하더라도 더 멋진 게시판명을 제시할 수 있으면 폭발적 활성화에 도움이 되니 우선 제공하자.

## 게시판

### `/r/announcements`
공지: 주디스 관리자로부터의 공지

### `/r/askjudys`
묻고답하기: 우주의 모든 지식
`TEXTONLY`

### `/r/blog`
주디스블로그: 주디스 관리자의 폭넓은 이야기

블로그에 대한 링크를 올리는 것이라 우리가 당장 `announcements`이외에 유지해야할 지 의문. 결국 게시판 이름만 확보하기로 함.


### `/r/books`
책: 책과 관련한 모든 것
`DISCUSSION_ENCOURAGED`

대화를 장려하며, 특별한 방향성 보다는 비매너를 배격하는 식의 운영.

- https://www.reddit.com/r/books
- In summary, this forum encourages thoughtful discussion in a civil manner. As a default we have our own great discussions but we are also a hub to lead you to other niche book forums, so please check out the sidebar for related subreddits and multireddits. 

### `/r/buyandsell`
장터: 사고 팔아요
`DISCUSSION_ENCOURAGED`

중고나라 대체가 목표.

~~개인정보 직접 올리기 금지. 오직 체계를 갖추고 중고거래하는 곳에 올린 글에 대한 링크만?~~

~~사고파는 링크를 올리는 것 보다는 그것에 대한 메타, 즉 정보를 공유하는 것도 괜찮아 보인다. 할인이 시작되었다거나 좋은 물건이 나왔다거나. 그럼 쇼핑과 중복되네...~~

https://www.reddit.com/r/Flipping/top/ 에서 말하길 This isn't a marketplace (/r/RedditBay) nor is it "look what i saw!" (/r/ThriftStoreHauls). 일단 Flipping와 ThriftStoreHauls를 비교해서 판단하자. 봐도 잘 모르겠다.

### `/r/cars`
자동차: 자동차와 관련한 모든 것
`DISCUSSION_ENCOURAGED`

정보위주의 링크 뿐 아니라 차에 대한 대화와 질의응답도 장려.

특이하게도 https://www.reddit.com/r/cars/top/ 에서는 바로 링크 거는거 보다 한마디 코멘트하고 링크 거는 경향이 보인다. No direct image/imgur links. ALL SUBMISSIONS MUST BE GIVEN CONTEXTIN A SELF POST. 그래서 imgur로 링크 걸때 글을 포스트해서 건다.

### `/r/celebs`
스타사진: 멋진 스타 사진은 모두 여기에
`LINKONLY`

### `/r/entertainment`
연예계: 연예계 소식 같이해요
`LINKONLY`

레딧은 리포팅 포스트를 허용하는데 우리는 걍 `LINKONLY`로 가자.

### `/r/fashion`
패션: 패션과 관련한 모든 것
`LINKONLY`

레딧은 링크만 허용한다.

- https://www.reddit.com/r/fashion
- Pretty self explanatory. Let's talk fashion and style... or in some cases, the lack thereof.
- Please don't link to online stores, fundraisers, or surveys! That's so spammy. It will also get you banned. Blogspam isn't cool either.
- Image-only submissions will be removed.Give them a try in one of the following subreddits:

### `/r/food`
음식: 음식과 관련한 모든 것
`LINKONLY`

레딧은 텍스트를 허용하지만 대부분 뻔히 인스타그램 링크인데 우리는 걍 링크온리로 갈까? 그래.

- https://www.reddit.com/r/food
- Be nice to each other.
- Only food-related posts are allowed.
- No overt blogspamming

### `/r/funny`
유머: 당신을 활짝 웃게하는 모든 것

`LINKONLY`

레딧은 유러러스 링크와 코미칼 텍스트를 같이 지원한다. 우리도 그럴까 생각했지만 일단은 링크만 공유하기로 하고 차후에 다시 고민해보자.

### `/r/gadgets`
가젯: 가젯과 관련한 모든 것
`LINKONLY`

레딧에서는 이것도 `car`처럼 바로 이미지, 비디오에 바로 링크하지말고 텍스트포스트를 통해 대화시작점을 제시하라고 권한다. 우리는 소식이 아닌 사용기등도 허용하되 링크만 올리자. 자신없어서 재검필요.

- https://www.reddit.com/r/gadgets
- No direct image or video links. If you wish to submit an image or video, do so in a selfpost and include a conversation starter.

### `/r/gaming`
게임: 게임과 관련한 모든 것
`LINKONLY`

역시 이것도 소식 이외에 다양하게 올리는 것을 허용하지만 대신 링크만. 하지만 선택이 맞는지 자신은 없다.

- https://www.reddit.com/r/gaming

### `/r/gifs`
움짤: 재미있는 움짤 같이 나누어요
`LINKONLY`

### `/r/hobby`
취미: 취미와 관련한 모든 것
`DISCUSSION_ALLOWED`

### `/r/judys.io`

### `/r/movies`
영화: 영화와 관련한 모든 것
`DISCUSSION_ENCOURAGED`

영화는 인스턴스가 적기 때문에 수준높은 대화를 장려해야 한다. 엔터테인먼트가 있기 때문에 텍스트온리도 가능하나 포스터나 트레일러 때문에 썸띵엘스.

### `/r/multihub`

### `/r/music`
음악: 멋진 음악 공유해요
`DISCUSSION_ALLOWED`

음악은 책에 비해 인스턴스가 많아서 링크온리로 할까도 공유했지만 그래도 한번씩 텍스트 포스트에의한 메가쓰레드는 필요하다.

### `/r/mystory`
체험: 재미있는 체험사연을 같이해요
`LINKONLY`

### `/r/newboards`
새로운게시판: 새로운 게시판 탄생을 알립니다
`LINKONLY`

### `/r/news`
새소식: 세상의 모든 소식
`LINKONLY`

https://www.reddit.com/r/news

### `/r/pics`
이미지: 같이 나누고 싶은 사진과 이미지
`LINKONLY`

### `/r/politics`
정치: 정치 관련 소식
`LINKONLY`

정치 포스트 수준 뻔하기 때문에 이건 LINKONLY

### `/r/hotdeal`
할인정보: 쇼핑 정보를 나누어요
`DISCUSSION_ENCOURAGED`

뽐뿌를 목표로 한다. 멋진 상품 진열대를 피하려면 레딧처럼 텍스트 포스트 기반으로 가는 것이 나아보인다. 양프 반대로 `DISCUSSION_ENCOURAGED`로 변경.

### `/r/society`
사회: 사회 관련 소식, 그리고 세상사는 이야기
`DISCUSSION_ALLOWED`

세상사는 이야기 때문에 대화시도를 막지 않았다. 하지만 싸움나기 쉽상이라 LINKONLY가 나을지도. 그러나 이 경우 외연이 너무 좁아져서 추가 게시판이 필요할지 모른다.

### `/r/sports`
스포츠: 스포츠와 관련한 모든 것
`DISCUSSION_ALLOWED`

소식도 소식이지만 대화를 포기하는 것은 좋은 선택이 아닌 것 같다. 적어도 한국에서 스포츠는 양질의 컨텐츠도 적고 정보의 차원에서 공유할만한 것도 승패 이외에는 적다. 가령 김연아 경기 끝나면 애들하고 이야기하고 싶어진다. 그래서 LINKONLY가 아니다.

### `/r/stocks`
주식: 주식과 관련한 모든 것
`DISCUSSION_ENCOURAGED`

### `/r/technology`
과학기술: 과학기술 관련 소식을 나누어요
`LINKONLY`

### `/r/television`
티비: 티비 프로그램과 관련한 모든 것
`TEXTONLY`

이건 양프가 의아할지도, 하지만 `funny`, `entertainment`가 있는 마당에, 그리고 티비를 소재로한 양질의 컨텐츠가 적은 마당에 여기는 대화를 위주로.

### `/r/travel`
여행: 여행과 관련한 모든 것
`DISCUSSION_ENCOURAGED`

### `/r/videos`
동영상: 재미있는 동영상을 나누어요
`LINKONLY`

### `/r/business`
비지니스: 경제, 경영, 투자, 부동산, 주식, 재태크 소식
`LINKONLY`

### `/r/wtf`
뭐이런: 욕나오는 상황을 모아보아요
`LINKONLY`

## joybro
### `/r/judysdev`
### `/r/catpics`
고양이사진: 예쁜 고양이 사진은 모두 여기에
`LINKONLY`

## 9beach

### `/r/sceptics`
스켑틱스: 미신과 주술에 맞서서!
`DISCUSSION_ENCOURAGED`
