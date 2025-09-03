### Wolds Hr Front End (React.js) (Express.js Api)

The Wolds Hr Front End site provides the front end to the Wolds Hr system, giving users the ability to manage human resources.

The project is developed using the [React.js](https://react.dev/) library.  

Other libraries used are: 
 
[React-hook-form (form library)](https://react-hook-form.com/)           
[React-redux (state container)](https://react-redux.js.org/)       
[React-router-dom (routing)](https://reactrouter.com/)       
[Axios (http client)](https://axios-http.com/)
  
The project is made up of the following areas:

- [Authentication](./Authentication)
- [Home](./Home-Page)
- [Employees](./Employees)
- [Employees (Import)](./Employee-Import) 
- [Employees (Import History)](./Employee-Import-History)

### Api

The project makes calls to the Express.js server api [wolds-hr-api-node-js API](https://github.com/HammerheadShark666/wolds-hr-api-node-js/wiki).

### Hosting

The Wolds Hr front end site is hosted on Azure, within a static web app. 

<img width="900" src="https://github.com/user-attachments/assets/4b7dbad0-5756-42a7-b774-1b6d4264ac87" />
 
Images are retrieved from Azure Storage Containers.

<img width="900" src="https://github.com/user-attachments/assets/e1811e61-497d-47e1-b3c1-8a229614b32e" />


### CI/CD 

The CI/CD process is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The merge to main triggers the ci/cd pipeline workflow to build and deploy the project to the Azure static web app **azure-static-web-apps-mango-plant-076b11e1e.yml**. 

### Code 

The pipeline workflow file can be found at [azure-static-web-apps-calm-wave-04d3d5f03.yml]([azure-static-web-apps-calm-wave-04d3d5f03.yml](https://github.com/HammerheadShark666/wolds-hr-api-node-js-fe-react/blob/main/.github/workflows/azure-static-web-apps-calm-wave-04d3d5f03.yml))

### Completed Pipeline Workflow

<img src="https://github.com/user-attachments/assets/737e06ed-4a3f-427a-a2ae-0eae2aa826b0" width="700"/> 
