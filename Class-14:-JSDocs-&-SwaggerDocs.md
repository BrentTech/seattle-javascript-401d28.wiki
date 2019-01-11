At the root level of the file you should have a doc folder. This folder is the best place for JSDocs, SwaggerDocs (for API), and a Readme when you distribute as a dev. Readme will have to be at root for github projects.

npm i swagger-ui-express
bring it in as a dependency
require in your swagger.json file from doc
router.use('/api/v1/doc/' swaggerUi.server, swaggerUi.setup(swaggerDocs));
