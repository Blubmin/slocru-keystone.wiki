###### NOTE: Part of this has been generated Keystone and the rest written by Andrew #
### Model #
``` javascript
{
	name: { type: Types.Name, required: true, index: true },
	email: { type: Types.Email, required: true, initial: true, index: true },
	phone: { type: String, initial: true, index: true },
	password: { type: Types.Password, initial: true },
	resetPasswordKey: { type: String, hidden: true }
}, 'Profile', {
	isPublic: { type: Boolean, default: true , label: 'Info is okay to be publicly displayed' },
	isStaff: { type: Boolean, default: false, label: 'Is on Staff With Cru' },
	isCommunityGroupLeader: { type: Boolean, default: false, label: 'Is a community group leader' },
	isMinistryTeamLeader: { type: Boolean, default: false, label: 'Is a ministry team leader' },
	isSummerMissionLeader: { type: Boolean, default: false, label: 'Is a summer mission leader' },
    // this conforms to ISO/IEC 5218, which is why the options are what they are.
	sex: { type: Types.Select, numeric: true, emptyOption: false, options: [{ value: 0, label: 'Unknown' }, { value: 1, label: 'Male' }, { value: 2, label: 'Female' }, { value: 9, label: 'Not Applicable' }] },
	schoolYear: { type: Types.Select, numeric: true, emptyOption: false, options: [{ value: 1, label: 'First' }, { value: 2, label: 'Second' }, { value: 3, label: 'Third' }, { value: 4, label: 'Fourth or greater' }], dependsOn: { isStaff: false } },
    test: {type: Types.Select, options: "test1 test2 test3".split(" ")},
	yearLeading: { type: Types.Date, format: 'YYYY', collapse: true },
	ministryTeams: { type: Types.Relationship, ref: 'MinistryTeam', many: true },
	summerMissions: { type: Types.Relationship, ref: 'SummerMission', many: true },
	// communityGroups: { type: Types.Relationship, ref: 'CommunityGroup', many: true }
}, 'Notifications', {
	notifications: {
		ministryTeamUpdates: { type: Boolean, default: true },
		communityGroupUpdates: { type: Boolean, default: true },
		summerMissionUpdates: { type: Boolean, default: true }
	}
}, 'Permissions', {
	isAdmin: { type: Boolean, label: 'Can administer the website' },
	isVerified: { type: Boolean, label: 'Has a verified email address' }
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

---

#### Get a user based on their phone number #

`GET /api/users/phone/:number`

**number :** the expected phone number (without formatting)

_**returns :**_ the expected user or null if none found