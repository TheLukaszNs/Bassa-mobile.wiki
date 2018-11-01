## Example Development Workflow - Sign Up (by @TheLukaszNs)
Let's see how we can use the Bassa-mobile project structure ([check it out there](https://github.com/scorelab/Bassa-mobile/wiki/Developer-Guide#directory-structure)), to develop the Sign-Up workflow.
1. Implement the [Sign-Up Container](../blob/master/app/containers/SignUp/index.js) and connect it to the `Redux` store.
```js
class SignUp {
  ...
};
...
export default connect(mapStateToProps, mapDispatchToProps)(SignUp);
```
2. Define the [navigation rules](../../blob/master/app/containers/RootNavigator.js).
```js
const AppNavigator = createStackNavigator({
  SignUp: { screen: SignUp },
  ...
});
```
3. Define the [types](../../blob/master/app/actions/types.js) required by actions and reducer.
```js
export const userActions = {
  USER_SIGN_UP: 'USER_SIGN_UP',
  SIGN_UP_USER_SUCCESS: 'SIGN_UP_USER_SUCCESS',
  SIGN_UP_USER_FAIL: 'SIGN_UP_USER_FAIL',
}
```
4. Define the `Redux` [actions](../../blob/master/app/actions/userActions.js).
```js
export const signUp = (username, email, password, confirmPassword) => ({
  type: userActions.USER_SIGN_UP,
  payload: {
    user_name: username, email, password, confirm_password: confirmPassword,
  },
});
```
5. Define the `Redux` [reducer](../../blob/master/app/reducers/userReducer.js).
```js
// In this particular example, we don't need the reducer
```
6. Add newly created reducer to the [root reducer](../../blob/master/app/reducers/index.js)
```js
const rootReducer = combineReducers({
  // The new reducer would have gone here
  ...
});

export default rootReducer;
```
7. Define the required API calls as a [service](../../blob/master/app/services/userService.js).
```js
import APIBuilder from '../helpers/APIBuilder';

const signUp = userData => APIBuilder.API.post('/api/regularuser', JSON.stringify(userData));
```
8. Define a `Redux` [Saga](../../blob/master/app/sagas/userSaga.js) to handle async operations involved in the Sign-Up workflow.
```js
...
function* signUpUser({ payload }) {
  try {
    const response = yield call(UserService.signUp, payload);
    if (response.status === 200) {
      yield put(handleSignUpSuccess(response.data));
      Alert.alert('Success', 'Please note that your account needs to be approved by an Admin before you Sign-In');
      yield put(resetToSignIn());
    } else {
      Alert.alert('Error', 'Sign-Up failed!');
      yield put(handleSignUpFailure(response.problem));
      yield put(resetToSignIn());
    }
  } catch (error) {
    Alert.alert('Error', 'Sign-Up failed!');
    yield put(handleSignUpFailure(error));
    yield put(resetToSignIn());
  }
}

export default function* userSaga() {
  yield all([
    takeEvery(userActions.USER_SIGN_UP, signUpUser),
  ]);
}
```
9. Write [tests](../../blob/master/__tests__/userActions.test.js) to validate the new code
```js
...
describe('User Actions', () => {
  ...
    test('Should create an action to SignUp', () => {
        const username = 'rand';
        const email = 'gayashanbc@gmail.com';
        const password = 'pass';
        const confirmPassword = 'pass';
        const expectedAction = {
            type: userActions.USER_SIGN_UP,
            payload: { user_name: username, password, email, confirm_password: confirmPassword }
        };
        expect(signUp(username, email, password, confirmPassword)).toEqual(expectedAction);
    });
  ...
});
...
```