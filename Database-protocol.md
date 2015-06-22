<pre>
user:
{
    userid      : string
    username    : string
    joindate    : date
    description : string
    icon_img    : string
    notebooks   : list ([ notebookID, notebookID, ... ])
}

diary:
{
    diaryID   : string
    notebookID : string
    notebookName : string
    context   : string
    img    : string
    userID  : string
    userName : string
    create_date : date
    create_time : time
    comments: list  [ {userID,comment_content}, {userID,comment_content}, ... ]
}
<pre>