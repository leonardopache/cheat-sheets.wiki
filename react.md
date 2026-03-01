[[Home]]

# React Cheatsheet

Quick setup notes for React projects, local development commands, and a few reminders for props, data flow, and routing.

## Init project
```bash
# Simple React app
npm init react-app [app-name]
# npx creation
npm install -g create-react-app
npx create-react-app [app-name]
# yarn creation
npm install -g yarn
yarn create react-app [app-name]

# Next.js
npm install -g create-next-app
npx create-next-app [app-name]


```

Use names like `hello-world-ui` or `john-dashboard` instead of generic placeholders when creating a new app.

## Install - Start - Debug
```bash
#Starts the development server.
npm start # or >yarn start 
#Starts the test runner.
npm test # or >yarn test
#Bundles the app into static files for production.
npm run build # or > yarn build

#Debugging with nodemon. (automatically restarting the node application when file changes)
npm install -g nodemon #globally to system path
npm install --save-dev nodemon #development dependency
#run
nodemon [node app file]



```

## References

Documentación oficial React.js
https://reactjs.org/docs/getting-started.html
2.Documentación oficial Create React App
https://create-react-app.dev
3.Repositorio librería axios
https://github.com/axios/axios
4.Async/await
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
5.Github Pages
https://pages.github.com
6.React Router
https://reactrouter.com/web/guides/quick-star

7.Add on to reactjs chrome
https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en

## Project reminders

-- Components in separated folder
-- Data json in separated folder

-- Tree of components 
APP -> navbar
    -> searchbar
    -> seasonfilter
    -> episodeList   -> {episode,...}

Example tree:

`App -> Navbar -> SearchBar -> UserList -> UserCard`


--converting array of data in components
    - from APP()

        $ import var from "json_file.json"
        var pass thru component 
        $ props ={var} 

 -to component
        receive props and get var from it 
        $ function abc(props)
        $ const { var } props
        iterate array and convert to array of component
        $ const varComponent = var.map(v, index => {
            return <component attribute1={v.attribute1} key={index} />
        })
        receive data in component
        $ function ({attribute1, ...})

--remove html tag with dangerousSetInnerHTML 
    dangerousSetInnerHTML={{ __html: attribute1}}

Only use `dangerouslySetInnerHTML` when the HTML is trusted or sanitized.
    
Liberia nativa 
    functio fetch 
    
Cliente HTTP Axios 
    axios.post(url, body, {parameters}).then(status.200).catch(failure)
    
    axios.get('url', {
        withCredentials: true, headers: {
            "Content-Type": "application/json"
        }
    })
        .then(response => {
            console.log(response);
        })
        .catch(err => {
            console.log(err.response)
        })
    }

Hooks and Router
- useState
    const [var, function] = useState(initial_value)

- useEffect
    useEffect(() => {
        ..do some action
    },[array_dependency])

Router
npm install react-router-dom
<ul>
    {list.map(l => <li >{l}</li>)}
</ul>

Use `key` values that come from stable IDs when possible, not just the array index.
