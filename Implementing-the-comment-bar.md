**How to add the comment bar on any layout/page in the MCMergeManager Scouting App**

**Step 1**

The first thing you'll want to do is use the <include/> tag in your XML to implement the comment bar layout. This can be a little finicky but just be patient and it should work. 
~~~~
<include android:id="@+id/comments"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         layout="@layout/comment_bar"/>
~~~~

**Step 2**

The second thing you need to do is declare the 2 text boxes. Make sure there final so they can be accessed by an inner class.

~~~~
final EditText teamNumber = (EditText) v.findViewById(R.id.teamNumber);

final EditText comment = (EditText) v.findViewById(R.id.comment);
~~~~
**Step 3**

Here, you will want to declare teamNum as a global variable so you can access and change it within the inner class later on.

~~~~
public static int teamNum = -1;
~~~~

**Step 4**

Next you will want to add your OnClickListeners as seen below:

~~~~
teamNumber.setOnKeyListener(new OnKeyListener()
        {
            public boolean onKey(View view, int keyCode, KeyEvent keyevent) {

                teamNum = CommentListener.getTeamNum(keyCode, keyevent, teamNumber, comment);
                if (teamNum == -1) {
                    return false;
                }
                return true;
            }
        });

        comment.setOnKeyListener(new OnKeyListener()
        {
            public boolean onKey(View view, int keyCode, KeyEvent keyevent) {
                CommentListener.saveComment(keyCode, keyevent, comment, teamNum, teamNumber, v, getContext());
                return true;
            }
        });
~~~~

**NOTE:** As you may have noticed, teamNum by default is equal to -1. This is do to the fact that we know that all team numbers are positive integers. Therefore, -1 as a default indicates the user has not written a valid team number.

**That's it.**
It's rather simple as most of the hard work is being done by the CommentListener object.

If you have question or issues come and chat with me. 
- Justin Toft

