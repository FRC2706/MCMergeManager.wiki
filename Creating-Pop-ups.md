## Create a fragment
    
The first thing you will want to do is create a fragment. "What is a fragment?" I hear you shout out with rage. A fragment is just a screen in an app, but smaller than the normal ones. You could use fragment_ball_pickup in the scouting app as an example. 

## Create a class 
Make sure to extend the DialogFragment Interface.
~~~~
public class BallShootingFragment extends DialogFragment{


    public BallShootingFragment() {
        // Empty constructor is required for DialogFragment
        // Make sure not to add arguments to the constructor
        // Use `newInstance` instead as shown below
    }

    public static BallShootingFragment newInstance(String title, FragmentListener listener) {
        BallShootingFragment frag = new BallShootingFragment();
        Bundle args = new Bundle();
        args.putString("title", title);
        frag.setArguments(args);
        frag.listener = listener;
        frag.ballsHeld = ballsHeld;
        return frag;
    }

   @Override
   public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View v = inflater.inflate(R.layout.fragment_ball_scoring, container);

        return v;
    }

   @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
       super.onViewCreated(view, savedInstanceState);
        final DialogFragment me = this;
    @Override
    public void onCancel(DialogInterface dialog) {
        super.onCancel(dialog);
//        listener.editNameDialogCancel(this);
    }

~~~~
 

This is stripped down example from BallShootingFragment.class, just be sure to change BallShootingFragment to your class name.

## Adding a button the teleop page

Next, you will want to create a button on the teleop scouting page. Once complete, add something like this to TeleopScouting.class.
~~~~
private void showClimbing() {
        FragmentManager fm = getFragmentManager();
        ClimbingFragment climbingFragment = ClimbingFragment.newInstance("Subscribe", this);
        climbingFragment.show(fm, "fragment_edit_name");
    }
~~~~
Just change the  Climbing stuff to your class name. After that, add the method into your OnClickListener like so:
~~~~
Button openClimbingFrag = (Button) findViewById(R.id.startedClimbingButton);
        openClimbingFrag.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                showClimbing();
            }
        });
}
~~~~
Your Pop-up should display now. If anything does not work or you have further questions, please consult Mike O or Justin T.

  
