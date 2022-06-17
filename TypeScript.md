TypeScript is a programming language developed and maintained by Microsoft and founded in 2012. It is a strict syntactical superset of JavaScript and adds optional static typing to the language. It is designed for the development of large applications and to JavaScript. As it is a superset of JavaScript, existing JavaScript programs are also valid TypeScript programs. Typescript can be used for server-side and client-side execution. The files for editing TypeScript need to be `.ts` files instead of `.js`. 

TypeScript offers users more control over their code. TypeScript makes sure the user has less errors in their code. The errors will be catched by the editor. For the following piece of code:

```typescript
const user = {
  firstName: "Tom",
  lastName: "van den Berg",
  role: "Student",
}

console.log(user.name)
```

Will appear the following error in the editor: 
```typescript
Property 'name' doesn't exist on type: '{ firstName: string; lastName: string; role: string; }'
```

In this way, errors in the code are found much faster and earlier, allowing development to go faster.

Another feature of TypeScript is that the data has to be described before using it. The props of a function have to be described before using it in a function. For example: 

```typescript
interface Account {
  id: number
  userName: string
  version: 1
}
 
function welcome(user: Account) {
  console.log(user.id)
}
```

TypeScript has a specific syntax for typing function parameters and return values.

```typescript
// the `: number` specifies that this function returns a number
function getTime(): number {
  return new Date().getTime();
}
```

### Conclusion
I think I'll use TypeScript in the future, because it helps me writing syntactically correct code. During the Weekly Nerds, almost every company we visited is using TypeScript, so this indicates that a lot of development teams use TypeScript.  

### Sources
- [Wikipedia](https://en.wikipedia.org/wiki/TypeScript)
- [TypeScript](https://www.typescriptlang.org/)
- [W3Schools](https://www.w3schools.com/typescript/index.php)