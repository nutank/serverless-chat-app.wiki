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