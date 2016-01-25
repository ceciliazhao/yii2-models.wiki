These are thoughts additional to [Open Issues](https://github.com/vistart/yii2-models/milestones/2.0.0) about good things of yii2-models next release.

# [BaseEntityModel](https://github.com/vistart/yii2-models/blob/master/models/BaseEntityModel.php)

* uses [EntityTrait](https://github.com/vistart/yii2-models/blob/master/traits/EntityTrait.php), which contains four traits: [GUIDTrait](https://github.com/vistart/yii2-models/blob/master/traits/GUIDTrait.php), [IDTrait](https://github.com/vistart/yii2-models/blob/master/traits/IDTrait.php), [IPTrait](https://github.com/vistart/yii2-models/blob/master/traits/IPTrait.php), [TimestampTrait](https://github.com/vistart/yii2-models/blob/master/traits/TimestampTrait.php).

# [BaseBlameableModel](https://github.com/vistart/yii2-models/blob/master/models/BaseBlameableModel.php)

* uses [BlameableTrait](https://github.com/vistart/yii2-models/blob/master/traits/BlameableTrait.php), which contains two traits: [ConfirmationTrait](https://github.com/vistart/yii2-models/blob/master/traits/ConfirmationTrait.php), and [SelfBlameableTrait](https://github.com/vistart/yii2-models/blob/master/traits/SelfBlameableTrait.php).

# [BaseUserModel](https://github.com/vistart/yii2-models/blob/master/models/BaseUserModel.php)

* uses [UserTrait](https://github.com/vistart/yii2-models/blob/master/traits/UserTrait.php), which contains three traits: [PasswordTrait](https://github.com/vistart/yii2-models/blob/master/traits/PasswordTrait.php), [RegistrationTrait](https://github.com/vistart/yii2-models/blob/master/traits/RegistrationTrait.php), and [IdentityTrait](https://github.com/vistart/yii2-models/blob/master/traits/IdentityTrait.php).

# [BaseUserRelationModel](https://github.com/vistart/yii2-models/blob/master/models/BaseUserRelationModel.php)

* inherits from [BaseBlameableModel](https://github.com/vistart/yii2-models/blob/master/models/BaseBlameableModel.php)
* uses [UserRelationTrait](https://github.com/vistart/yii2-models/blob/master/traits/UserRelationTrait.php), which contains [MultipleBlameableTrait](https://github.com/vistart/yii2-models/blob/master/traits/MultipleBlameableTrait.php), and some methods aliases.