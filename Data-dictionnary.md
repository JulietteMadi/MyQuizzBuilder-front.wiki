# Authentication

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-66ae7d6e-7fff-c63f-0875-825ff2e30885"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
pseudo | String | Required, 1 to 255 characters, Maj and Min, - or _ accepted, unique
email | String | Required, 1 to 255, must be email
password | String | Required, 7 to 50 characters, must contain at least one caps, one lowercase, one number and one among !/:()

</div></b><!--EndFragment-->
</body>
</html>

# Topic (thème)
## Main
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ae13827f-7fff-d262-2e65-277add570e1b"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
Name | String | Required, 5 to 255 characters
Topics | Topic | Required, 5 to 50 objects

</div></b><!--EndFragment-->
</body>
</html>

## Topic Type
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8da9dbcc-7fff-1428-eb18-082825123232"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
url | String | Required, 1 to 255 characters, must be url
name | String | Required, 5 to 255 chars
image | file | Required, less than 1mo

</div></b><!--EndFragment-->
</body>
</html>


# Quizz
## Main
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6302f3a3-7fff-7609-1485-280c57ca115a"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
name | String | Required, 1 to 255 characters
image | file | Required, less than 1mo
question | Question | Required, 5 to 50 questions

</div></b><!--EndFragment-->
</body>
</html>

## Question Type
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-36ecdcd2-7fff-ceba-5c3f-ac3518c46a6a"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
name | String | Required, 1 to 255 characters
topic | Topic | Required, 1 topic
answer | Answer | Required, 4 answers
answerDescription | String | Required, 20 to 1000 characters

</div></b><!--EndFragment-->
</body>
</html>

## Answer Type
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a3cf80d7-7fff-3bbe-3750-1ab69bf035e6"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Constrains
-- | -- | --
name | String | Required, 1 to 255 characters
valid | Boolean | Among the 4 questions, 1 to 4 true

</div></b><!--EndFragment-->
</body>
</html>