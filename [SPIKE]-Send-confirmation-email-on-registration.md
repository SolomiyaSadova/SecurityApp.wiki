# Definition of done:
- ## describe registration flow with a confirmation email (using diagram)
  https://drive.google.com/file/d/1HFg2WyAChEemFu4mf7eST-If9zt4KAvm/view?usp=sharing
  https://drive.google.com/file/d/1e9WCM4jJgJcoC9TkC7QYeROrBPEJIHx-/view?usp=sharing

The first option: we add to the user class the "activate" field. At user saving in db (and we do it before email confirmation), the value of this field is false. After successful confirmation of the email, its value changes to the opposite and the user's account is activated

The second option is to save user after email confirmation, but then we need some storage for verification tokens (not sure if we really need it in the first option)

- ## Q: save users in DB before getting confirmation?
  There are two ways (described in diagrams)

- ## generate expired confirmation link
  Add activate field and save user in DB before email confirmation: https://www.baeldung.com/registration-verify-user-by-email

- ## mail server integration
  Mail Sender project examples: https://turkogluc.com/spring-email-with-thymeleaf/
                                https://www.baeldung.com/spring-email-templates
                                https://www.yamicode.com/snippets/send-mail-using-java-mail-spring-boot-thymeleaf