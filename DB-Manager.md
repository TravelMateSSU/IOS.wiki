# DB

## Schema

Table name = categories

CODE = TEXT PRIMARY_KEY  // 카테고리 코드

NAME = TEXT // 카테고리 코드에 맵핑되는 이름



## Swift

`DBManager.swift` 는 DB를 관리합니다.

`Realm` DB를 이용하고 있습니다.

`func copyCategories()` 함수는 sqlite categories DB를 Realm으로 복사합니다.

복사 하기 전에 유저가 최초 접속한 상태인지 확인해야 합니다.



`func categoryName(categoryCode: String) -> String` 

**params **

- categoryCode
  카테고리 코드

**return **

해당하는 카테고리 이름 ex) Input : A01, Output: "관광지"



`func categories() ->[CategoryDto]` 함수는 Categories DB 내의 모든 내용을 `CategoryDto` 객체 배열로 나타냅니다.



`func categoriesDict() -> [String:String]`함수는 Categories DB 내의 모든 내용을 `CategoryCode(Key):Name(Value)` `Dictionary`로 나타냅니다.