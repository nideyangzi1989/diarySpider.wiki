<pre>
host: localhost
port: 27017
db name : diarySpider

collections:
coll_user:
{
    userid      : string
    username    : string
    joindate    : date
    description : string
    icon_img    : string
    notebooks   : list ([ notebookID, notebookID, ... ])
}

coll_diary:
{
    diaryid      : string
    notebookid   : string
    notebookname : string
    context      : string
    img          : string
    userid       : string
    username     : string
    create_date  : date
    create_time  : time
    comments     : list  [ {userid,comment_content}, {userid,comment_content}, ... ]
    status       : string (0 normal, 1 outdate, 2 not found) 
}
<pre>