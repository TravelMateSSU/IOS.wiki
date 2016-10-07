# TourAPI 

## Swift

`TourAPIManager.swift` 는 투어 API를 사용할 수 있는 클래스입니다.

> 사용하기에 앞서 TourAPIManager 클래스를 사용하는 class는 반드시 TourAPIDelegate를 상속받아야 합니다.



`func querySearchByKeyword(keyword: String)`  함수는 관광지를 키워드로 검색합니다. 

**params** 

- keyword
  검색할 키워드



**return**

직접적인 리턴값은 없지만 `delegate`의 `searchByKeyword(touristList: [Tourist])`를 통해 키워드를 가진 관광지 리스트를 넘겨줍니다.

쿼리에 실패했을 경우 `delegate`의 `searchByKeywordFailed()`함수가 호출되게 됩니다.



`func querySearchById(tourist: Tourist)`  함수는 관광지 상세정보를 고유 Id로 검색합니다.

**params** 

- tourist
  검색할 관광지 정보가 담긴 객체
  `.contentId`, `.contentTypeId` 속성 값만 들어있으면 됩니다. 



**return**

직접적인 리턴값은 없지만 `delegate`의 `searchById(tourist: Tourist)`를 통해 키워드를 가진 관광지를 넘겨줍니다.

쿼리에 실패했을 경우 `delegate`의 `searchByIdFailed()`함수가 호출되게 됩니다.
