* 하스켈 websockets 패키지: https://hackage.haskell.org/package/websockets
* 하스켈 wuss 패키지: https://hackage.haskell.org/package/wuss
 * secure websocket 연결하려면 이걸 추천
 * websockets 패키지의 Websocket.runClient로 secure 연결이 안된다
  * 아마 복잡한 연결 설정을 만들고 runClientWithStream를 쓰면 될 듯
  * 간편한 wuss를 쓰자
* JSON 파서: https://hackage.haskell.org/package/aeson