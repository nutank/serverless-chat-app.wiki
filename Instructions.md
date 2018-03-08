``git clone https://github.com/nutank/serverless-chat-app.git  

`firebase use --add`


`FriendlyChat.prototype.initFirebase = function() {


  // Shortcuts to Firebase SDK features.
  this.auth = firebase.auth();
  this.database = firebase.database();
  this.storage = firebase.storage();

  // Initiates Firebase auth and listen to auth state changes.
  this.auth.onAuthStateChanged(this.onAuthStateChanged.bind(this));


};
`

`On Sign In

// Signs-in Friendly Chat.
FriendlyChat.prototype.signIn = function() {
  
// Sign in Firebase using popup auth and Google as the identity provider.
  var provider = new firebase.auth.GoogleAuthProvider();
  this.auth.signInWithPopup(provider);
};




 
// Sign out of Firebase.
  this.auth.signOut();`


`On Successful Login

FriendlyChat.prototype.onAuthStateChanged = function(user) {
  		if (user) { // User is signed in!		
// Get profile pic and user's name from the Firebase user object.
    	var profilePicUrl = user.photoURL;
    	var userName = user.displayName;

Detect if user actually logged in
// Returns true if user is signed-in. Otherwise false and displays a message.
	FriendlyChat.prototype.checkSignedInWithMessage = function() {
  		// Return true if the user is signed in Firebase
  		if (this.auth.currentUser) {
    		return true;
 	 }	`