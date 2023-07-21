- [녹픽던 모딩의 기초 - 1](https://m.blog.naver.com/hoto-cocoa/222759849884)
- [녹픽던 모딩의 기초 - 2](https://m.blog.naver.com/hoto-cocoa/222759912222)
- [특수맵 추가하기](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=30705&search_head=60&page=1)
- [인벤토리 칸 수 늘리기](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=31174&search_head=60&page=1)
- [안드로이드 스튜디오 단축키 및 기능](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=29713&search_head=60&page=1)
- [특성 추가에 따른 줄바꿈이 필요할 때](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=29721&search_head=60&page=1)
- [도트 찍기](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=25569&search_head=60&page=1)
- [UI 색 바꾸기](https://gall.dcinside.com/mgallery/board/view/?id=spd&no=27619&search_head=60&page=1)
- [3번째 세부 직업 추가하기](https://m.dcinside.com/board/spd/22335)
- [직업 추가하기](https://www.youtube.com/watch?v=lxNCMRxwK4w&t=263s&ab_channel=%EC%BD%94%EC%BD%94%EC%95%84)
- PC 화면에서 버프에 숫자(지속 시간 등)가 뜨게 하는 메소드는 iconTextDisplay()임
- 버프 획득 시 무한로딩이 걸리는 경우 act()에 spend(TICK)이 빠져 있지는 않았는지 체크, 반격 기능일 경우 callBack()안에 next()사용해볼 것
- 버프가 메인메뉴 갔다 왔을 때 증발하는 경우 초기에 지정해주는 값에 외부 참조가 있는지 체크
- [안드로이드 스튜디오에서 한글이 깨질 때](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=eominsuk55&logNo=220494582420)
- 세이브 로드 시 버프 혹은 아이템이 사라지는 경우 초기값에 외부 참조가 있는지 체크
- 세이브 로드 시 버프의 액션버튼이 사라지는 경우 restoreFromBundle()에 ActionIndicator.setAction(this)를 넣을 것
- 만약 안드로이드 스튜디오에서 실제로는 존재하지 않는 라인이 추가되어 보기 불편할 경우 Settings(Ctrl+Alt+S) - Inlay Hints - Code vision을 비활성화할 것
- callBack()을 사용할 때 턴을 소모하지 않으면 다음 동작까지 행동을 지연시킬 수 있다(ex. 공격 후 다음 행동시 데미지 등)
- 공격 시 번개 이펙트 및 연쇄 데미지 효과를 주고 싶다면 다음 코드를 적절히 변형해 사용할 것
> ArrayList<Lightning.Arc> arcs = new ArrayList<>();
> 	ArrayList<Char> affected = new ArrayList<>();
> 	affected.clear();
> 	arcs.clear();
> 
> 	Shocking.arc(hero, enemy, 2, affected, arcs);
> 
> 	affected.remove(enemy); //defender isn't hurt by lightning
> 	for (Char ch : affected) {
> 		if (ch.alignment != hero.alignment) {
> 			ch.damage(Math.round(dmg*0.2f), this);
> 		}
> 	}
> 
> 	hero.sprite.parent.addToFront( new Lightning( arcs, null ) );
> 	Sample.INSTANCE.play( Assets.Sounds.LIGHTNING );
- 