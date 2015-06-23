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
    diaryid      : string
    notebookid   : string
    notebookname : string
    context      : string
    img          : string
    userid       : string
    username     : string
    create_date  : date
    create_time  : time
    comments: list  [ {userid,comment_content}, {userid,comment_content}, ... ]
}
<pre>