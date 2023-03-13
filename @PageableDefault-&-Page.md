## `PageableDefault`?
`Pageable` 객체 앞에 `@PageableDefault`를 사용하여 # 기본값을 설정하는 어노테이션입니다.


## `Pageable`의 동작원리
`Controller`의 매개변수인 `Pageable`은 `SpringMVC`가 요청 파라미터로부터 기본 설정된 파라미터 값이 존재하는 경우 `Pageable` 객체를 생성하려고 시도합니다. 이때 기본 설정된 파라미터는 다음과 같습니다.
* `page` : 조회할 페이지 번호 (default : 0)
* `size` : 한 페이지 당 조회 갯 수 (default : 20)
* `sort` : 정렬 기준 (정렬할 기준컬럼, ASC|DESC)
위와 같은 기본 설정을 가지고 `Pageable`객체를 `Handling`할 수 있습니다.

## `Pageable` 커스터마이징 하는 법
[Pageable 커스터마이징](http://devstory.ibksplatform.com/2020/03/spring-boot-pageable.html)


## 페이징 정보가 둘 이상인 경우
### 접두사로 구분합니다.
### `@Qualifier`에 접두사명 추가하여 사용할 수 있습니다.
```java
public String list(
 @Qualifier("post") Pageable memberPageable,
 @Qualifier("member") Pageable orderPageable, ... 
```
그러나 복잡한 경우에는 sort조건을 별도록 넘기는 것이 좋습니다.

여러개의 칼럼을 정렬 기준으로 설정하기 위해서는 `@SortDefault`를 사용하여 다중컬럼으로 정렬할 수 있습니다.

## 다중 컬럼으로 정렬하는 법
1. Sort로 배열을 받기때문에 여러개의 정렬 기준을 넣어주는 방법
2. `id`는 asc, `createdAt`은 desc로 정렬하고 싶다면?
=> `@SortDefaults`를 사용하여 구현할 수 있다.
`@SortDefault` 내부에 선언된 `@SortDefaults`을 사용하여 다음과 같이 사용할 수 있습니다.
`@SortDefaults`은 여러 개의 `@SortDefault`를 사용하기 위한 Wrapper어노테이션이라고 명시되어 있습니다.

<img src="https://raw.githubusercontent.com/Shane-Park/mdblog/main/backend/spring/multi-field-default-sorting.assets/image-20220917223710213.png" alt="@SortDefaults" style="margin-left: 32px;" />


```java
@GetMapping
public ApiResponse findAll(
  @SortDefault.SortDefaults({
    @SortDefault(sort = {"id"}, direction = Sort.Direction.ASC),
    @SortDefault(sort = {"createdAt"}, direction = Sort.Direction.DESC)})
  @PageableDefault Pageable pageable
) {
  Page<Quiz> result = quizService.findAll(pageable);
  return ApiResponse.Companion.ok(
    new PageImpl<>(result.stream().map(quiz -> QuizDto.Companion.of(quiz)).collect(Collectors.toList()),
                   pageable,
                   result.getTotalElements()));
}
```



