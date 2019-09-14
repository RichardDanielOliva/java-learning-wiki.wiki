The substitution principle, which is also known as the Liskov Substitution Principle is an important concept in object-oriented programming because it allows you to write maintainable and reusable code. The idea here is that the subtypes must be replaceable for the super type references without affecting the program execution.

This principle was written by Barbara Liskov in 1988. This principle is very closely related to Open Closed Principle(OCP), violation of LSP in turn violates the OCP. Let me explain:

If the subtype is not replaceable for the supertype reference, then in order to support the subtype instances as well we go ahead and make changes to the existing code and add the support. This is a clear violation of OCP.

## References
