**After downloading**
1. Run docker compose and use API

**important**
* _U can connect API on 3000 port_

**How to use API**
1. Login. 
* /api/login 
* Post method need to send u Phone and Password. 
2. Register. 
* /api/register
* Post method need to send Phone, Password and ConfirmPassword. 

**Authorize**

3. Get sorted posts
* /api/posts?from={date}&to{date} 
* Get method to get post sorted of from/to format. 
4. Get top ten words. 
* /api/topten
* Get method to get top ten most popular words in post description. 
5. Search
* /api/search?text={value}
* Get method to get posts were contains value text




 