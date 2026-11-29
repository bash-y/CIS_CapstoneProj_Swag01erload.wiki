# Threat and baseline

The scenario assumes a customer device is untrusted. The café needs the Business portal to remain available to employees while restricting Guest access. DVWA is the deliberately vulnerable training application. The Business portal serves as a separate availability check.

Before segmentation, the Guest client reached DVWA and the Alpine workstation. DVWA returned an HTTP redirect. The workstation answered pings while its tested service ports were closed. A scripted web check initially produced no output, and an authenticated follow-up in the initialized lab recorded the intended application exposure. These observations establish different levels of access. [Dated baseline](https://github.com/bash-y/CIS_CapstoneProj_Swag01erload/blob/main/evidence/attack/undefended-validation-20261027T055623Z.md)

The defended checks compare the same target from Guest and Business and verify that ordinary use still works. [Defenses and results](https://github.com/bash-y/CIS_CapstoneProj_Swag01erload/wiki/Defenses-and-Results)
