Personal Dashboard App

This assignment is a complete application that combines a login/logout system with a user-specific dashboard. It is designed to demonstrate all four key hooks in a practical and structured way.


The goal is to build a Personal Dashboard with a user authentication system. When a user first visits the app, they'll see a simple login form. After logging in, the view will switch to a personalized dashboard displaying a welcome message and a simulated "data" section. A logout button will allow them to return to the login screen.

1. State Management with useState: Your application will need to manage the following pieces of state in your main App.js component:
isLoggedIn: A boolean state variable that tracks whether a user is authenticated. Initialize this to false.
currentUser: An object state variable to hold the user's information, such as { username: 'John Doe' }. Initialize this to null.
Login & Logout Functions: Create two functions, handleLogin and handleLogout, that will update these state variables.
handleLogin will set isLoggedIn to true and populate currentUser with a dummy user object.
handleLogout will set isLoggedIn to false and currentUser back to null.
2. Side Effects with useEffect: This is where you'll handle persistent sessions and logging.
Session Persistence: On the initial render of the App component, use useEffect to check for a previously saved user in the browser's localStorage. If a user exists, automatically set the isLoggedIn and currentUser states to reflect a logged-in session. This effect should only run once when the component mounts.
Data Synchronization: When a user successfully logs in, use another useEffect to save the currentUser object to localStorage. This effect should have currentUser as its dependency, so it only runs when the user's login state change
3. Global State with useContext: You'll create a single UserContext to share the authentication state and functions across your application's components.
Create Context: In a new file UserContext.js, create and export a UserContext object using createContext.
Provide Context: Wrap your entire application with <UserContext.Provider>. The value prop of the provider will be an object containing isLoggedIn, currentUser, handleLogin, and handleLogout.
Consume Context:
Create a Header component that uses the useContext hook to access the authentication status. It should conditionally render a "Login" button or a "Welcome, [Username]!" message with a "Logout" button.
Create a Dashboard component that is only rendered when the user is logged in. This component will use useContext to display the currentUser's name.

Tips: 
1. Use as many components as you can to separate the logic
2. Keep functions in utils folder and use them inside components to reduce complexity

How it should look: login-eight-ivory.vercel.app
