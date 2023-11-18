
# Basic Information on Web Services and APIs

## Main Topics

### 1. Web Services (SOAP/XML)
- **Documentation**: Uses WSDL format, typically found in the `?wsdl` path.
    - Example: [DNE Online Calculator](http://www.dneonline.com/calculator.asmx) ([WSDL Document](http://www.dneonline.com/calculator.asmx?wsdl))
    - **Tools**: 
        - [SOAPUI](https://www.soapui.org/)
        - [WSDLer Burp Suite Extension](https://portswigger.net/bappstore)

### 2. REST APIs (JSON)
- **Documentation**: Standard documentation is the WADL file.
    - Example: [W3C WADL](https://www.w3.org/Submission/wadl/)
    - Developer-friendly API representation tools like [Swagger UI](https://swagger.io/tools/swagger-ui/) (check the demo on the page)
    - **Tools**: 
        - [Postman](https://www.postman.com/)

### 3. GraphQL
- **Labs**: 
    - [VAmPI](https://github.com/davtur19/VAmPI): A vulnerable API with Flask, includes vulnerabilities from OWASP Top 10.

## Tricks and Techniques

### SOAP/XML
- Vulnerabilities: Possible XXE, try using CDATA tags for payloads.
- **DTD Declarations**: Often disallowed in user input.

### Checking Access
- Test different privilege levels on API endpoints.
- **CORS**: Verify CORS configurations for CSRF vulnerabilities.

### Patterns and Endpoint Discovery
- Look for API patterns and try discovering new endpoints.
- Example: `/api/albums/<album_id>/photos/<photo_id>` → Try `/api/posts/<post_id>/comment/`
- **Fuzzing**: Use tools to discover new endpoints.

### Parameter Manipulation
- Add or replace parameters in requests.
- Example: `/api/MyPictureList?user_id=<other_user_id>`
- Parameter pollution and wildcard usage.

### HTTP Request Methods
- Experiment with different methods: GET, POST, PUT, DELETE, PATCH.

### Request Content-Type Variations
- Play with `x-www-form-urlencoded`, `application/xml`, `application/json`.
- Send unexpected data types in JSON.

### Route Manipulation
- Experiment with URL encoding and paths.

### Version Checking
- Test against different API versions for vulnerabilities.
- **Automated Approach**: Use Burp's AutoRepeater with replacement rules.

## 🛡️ API Security Empire Cheat Sheet

- **Author**: Momen Eldawakhly (Cyber Guy)
- **Contents**: Mindmaps, tips, resources for API Security and Penetration Testing.
- **OWASP Top 10**: [OWASP API Security Top 10](https://github.com/OWASP/API-Security/blob/master/2019/en/dist/owasp-api-security-top-10.pdf)

## 🚪 Gates to API Security

### 🚪 First Gate: Recon
- **Tools**: BurpSuite, FFUF, Arjun, Postman, SecLists, FuzzDB, SoapUI, GraphQL Voyager, Kiterunner, unfurl
- **Labs for Practice**: vapi, Generic-University

### 🚪 Second Gate: Attacking
- **Attacking RESTful & SOAP**: [PDF Version](#) | [XMind Version](#)
- **Attacking GraphQL**: [PDF Version](#) | [XMind Version](#)

## Tools for API Testing and Exploitation
- **List of Tools**:
    - [kiterunner](https://github.com/assetnote/kiterunner)
    - [automatic-api-attack-tool](https://github.com/imperva/automatic-api-attack-tool)
    - [Astra](https://github.com/flipkart-incubator/Astra)
    - ... _and many more listed_