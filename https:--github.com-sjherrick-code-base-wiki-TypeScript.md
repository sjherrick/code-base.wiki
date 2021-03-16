Fetch API data (the linter doesn't like the way I did the hooks, but it works):

`import * as React from "react";`
`import axios from "axios";`
`import "./styles.css";`
`const {useEffect, useState} = React;`
`// https://randomuser.me/api`
`interface userName {`
  `first: string;`
  `last: string;`
  `title: string;`
`}`
`interface userPicture {`
  `thumbnail: string;`
`}`
`interface userInfo {`
  `name: userName;`
  `picture: userPicture;`
`}`
`const fetchRandomData = (pageNumber: number): Promise<any> => {`
    `return axios.get(`https://randomuser.me/api?page=${pageNumber}`)`
        `.then(({data}) => {`
            `console.log(data);`
            `return data;`
        `})`
        `.catch(err => {`
            `console.error(err);`
        `})`
`}`
`export default function App() {`
    `const [nextPageNumber, setNextPageNumber] = useState(1);`
    `const [userInfos, setUserInfos] = useState<any>([]);`
    `// const [randomUserJSON, setRandomUserJSON] = useState('');`
    `const fetchNextUser = () => {`
        `fetchRandomData(nextPageNumber).then((randomData) => {`
        `// setRandomUserJSON(JSON.stringify(randomData, null, 2) || 'No user data found.');`
        `if (randomData === undefined) return;`
        `const newUserInfos = [`
          `...userInfos,`
          `...randomData.results,`
        `]`
        `setUserInfos(newUserInfos);`
        `setNextPageNumber(randomData.info.page+1);`
        `});`
    `}`
    `useEffect(() => {`
        `fetchNextUser();`
    `}, []);`
    `const getFullUserName = (userInfo: userInfo) => {`
      `const {name: {first, last}} = userInfo;`
      `return `${first} ${last}`;`
    `}`
    `return (`
        `<div className="App">`
            `<h1>Hello Adam</h1>`
            `<h2>React sandbox!</h2>`
            `<button onClick={() => {`
                `fetchNextUser();`
            `}}>Fetch Next User</button>`
            `{`
              `userInfos.map((userInfo: userName, idx: number) => (`
              `<div key={idx}>`
                `<p>{getFullUserName(userInfo)}</p>`
                `<img src={userInfo.picture.thumbnail} />`
              `</div>`
              `))`
            `}`
            `{/* <pre>`
                `{randomUserJSON}`
            `</pre> */}`
        `</div>`
    `);`
 `}`