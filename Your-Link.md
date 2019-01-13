## YourLink
Link that user saved.

- URL (use as ID) : String
- tags : List<String>
- read : boolean

### Need to...
- get YourLink list by tag
- get YourLink By URL
   - substract saved link from recommend/follow link list


### Save to
#### Caching in Redis
- tags:$(user-id) 
- ... 

...
Tag 별로 YourLink ID 목록을 저장 -> elastic search 가 해주는 기능인데 안쓸이유가 뭐가있지
user 별로 index 구성하면 하나가 커질 이유가 없을 것 같은데
elastic search 결과가 100% 정확하지 않은 건 괜찮을까? 

만약 추천기능이 들어가면 그건 YourLink을 저장하는게 아니라 Link를 저장해야하고
따로 elastic search를 구축

  
