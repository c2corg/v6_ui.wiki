Captcha
-------

Captcha configuration is done through https://www.google.com/recaptcha/admin .
The public key is used in the UI. The corresponding secret key is used in the API.


Health service
--------------

To get information about a running UI instance, e.g. its version and the
status of its components, the health service `/health` can be used:

    GET http://localhost:6543/health


Developer Tips
--------------

The UI is mainly built using the following components:
* Pyramid (Python framework) http://docs.pylonsproject.org/en/latest/
* AngularJS (Javascript framework) https://angularjs.org/
* Maps:
 * OpenLayers 3 http://openlayers.org/
 * ngeo https://github.com/camptocamp/ngeo
