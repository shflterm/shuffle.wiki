# Lua Script
Lua 스크립트는 Shuffle앱을 쉽고 빠르게 만들기 위한 스크립트입니다.

# 만드는방법
## 1. 개발환경 설정하기

```
[APP]
 ↳ lib
    ↳ entrypoint.lua
   run.shfl
   help.shfl
```

## 2. run.shfl & help.shfl 작성하기
run.shfl은 Shuffle 앱 실행시 필요한 정보를 담아놓는 파일입니다.
```json
# run.shfl
{
  "version": 2, # 스크립트 버전
  "libpath": "lib/entrypoint.lua" # 엔트리포인트 파일의 경로
}
```

help.shfl은 Shuffle에서 자동완성(Suggestion)시 필요한 정보를 담아놓는 파일입니다.
```json
# help.shfl
{
  "children": [
    {
      "type": "option", # option:사용자의 입력(변동되는값) / subcommand:하위명령어(고정된값)
      "name": "name", # option일 때, ID / subcommand일 때, 이름
      "description": "Specifying where to go" # 자연어 처리 기능이 사용할 설명 *자세할수록 좋음
    }
  ]
}
```

## 3. entrypoint.lua 작성하기

```lua
function entrypoint()
    local name = args[1] -- 첫번째 옵션을 가져옴
    print("Hello, "..name.."!") -- "Hello, (이름)!"을 출력
end

function suggest()
    if suggestId == "name" then -- suggestId(help.shfl의 name부분)이 name일 때
        return {"Kim", "Lee", "Park"} -- 추천에 Kim, Lee, Park을 추가
        -- 사용할 수 있는 추천 모두 반환해도, shuffle이 사용자의 입력을 바탕으로 가장 알맞은 추천을 사용자에게 제공합니다.
    end
    return {} -- 아무것도 아닐때
end
```

### 3.1 entrypoint에서 사용할 수 있는 변수
**workspace**:
```
workspace.dir = 현재 디렉토리
```

**args**:
```
args[1~n] = 입력된 argument
```

### 3.2 suggest에서 사용할 수 있는 변수
**workspace**:
```
workspace.dir = 현재 디렉토리
```

**suggestId**:
```
suggestId = help.shfl에 추천한 name의 값
```

### [3.3 Shuffle Lua Script API](https://github.com/shflterm/shuffle/wiki/Lua-API)