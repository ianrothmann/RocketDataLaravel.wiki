The Manipulation package is built to provide an interface for common create and update operations. The process is as follows:
1. Create a Manipulation Definition
2. The definition could be used to generate forms on client side, typically for use with `RocketForm`
3. The result of the form is then handled by the Manipulation Handler.

This package can do some pretty awesome things:
* Define a form based on an Eloquent model. The form could also include related BelongsTo or HasOne relations to be created or updated with the main model.
* Field definitions can be Fields or Relations. All operations is handled automatically.

