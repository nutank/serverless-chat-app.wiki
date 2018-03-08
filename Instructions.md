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