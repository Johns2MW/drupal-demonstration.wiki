Summary: This module, OG subgroups, allows for a hierarchical structure to be created within Drupal. This means that groups can be nested within each other, which allows for main groups, large groups with 'subgroups', smaller, more specific groups in it's audience. Some of the extra fields/rules that are now created with this submodule allow for the inheritance of users and permissions down hierarchical lines, which is what will be shown in the below steps. In simple terms, we're trying to get it so if we add an administrator to the main group, the user is also an administrator in all of the subgroups as well.



Step 1)  Download OG, OG subgroups, all dependencies, and all other OG modules in the image below. 
 ![](https://cloud.githubusercontent.com/assets/19668228/15941150/db612d60-2e4c-11e6-8e56-a31073535e41.PNG)
2) Create roles for your groups – I created two, a member, and an admin member. Insert your title for your role in the empty field, and then hit ‘add role’.
![](https://cloud.githubusercontent.com/assets/19668228/15941162/db78f9f4-2e4c-11e6-8cce-6e433a642e1e.PNG)
3) Your admin role should have all permissions enabled. Your member or ‘tester’ role should have the following permissions enabled, but you may tweak these roles to fit your custom build.
![](https://cloud.githubusercontent.com/assets/19668228/15941164/db8597f4-2e4c-11e6-99db-43afcec87a99.PNG)
4) Create two content types, one for the main group, and one for the subgroup. In my example, I’ve named my main group type ‘Group’, and my subgroup type ‘Subgroup’. 
![](https://cloud.githubusercontent.com/assets/19668228/15941153/db682fb6-2e4c-11e6-931d-859bc11ae348.PNG) 
5) Edit the OG field settings – go to Home > Administration > Configuration > Organic groups. In the ‘bundles’, select your Subgroup content type, and add the Group, Groups Audience, Group roles and Permissions, Group user permission inheritance, and Group user inheritance. This content type should work without Group Roles and Permissions, but I would enable it anyways. 
 ![](https://cloud.githubusercontent.com/assets/19668228/15941155/db6a4c24-2e4c-11e6-95e5-42c687bdcd0a.PNG)
6) Do the same for your Group content type. I’ve mistakenly called it ‘main group’ in this picture, but you can see it’s ‘group’ on the tab to the left.  
![](https://cloud.githubusercontent.com/assets/19668228/15941158/db7243fc-2e4c-11e6-9065-ed65de78b728.PNG)
![](https://cloud.githubusercontent.com/assets/19668228/15941153/db682fb6-2e4c-11e6-931d-859bc11ae348.PNG)
7) Edit your content types. For both your group and subgroup types, your Organic groups settings should be on Group only, and not Group Content – if group content is selected and whited out, disable it in modules. Do not select any target bundles, and your two content types should be shown. 
![](https://cloud.githubusercontent.com/assets/19668228/15941151/db677044-2e4c-11e6-92a5-948f7d6fa51d.PNG) 
8) After changing your organic groups settings, go to ‘manage fields’ – you can see the tab in the top middle of the previous image.
![](https://cloud.githubusercontent.com/assets/19668228/15941152/db681b66-2e4c-11e6-8880-94bbb25e2279.PNG)  
9) Open the ‘Group Roles and Permissions’ edit tab, and edit Group audience such that it matches the picture below. 
![](https://cloud.githubusercontent.com/assets/19668228/15941154/db684992-2e4c-11e6-872a-6271f3bf81b6.PNG)
10) Now’s time for the actual subgroups commands. As you can see, my user in another page, Drew, has no admin access to either mangroup1, or subgroup1. So, we will add him to maingroup1, and this will add him to maingroup2. Because we will also give admin access to drew in maingroup1, he can view and edit content in the subgroup as well. 
![](https://cloud.githubusercontent.com/assets/19668228/15941156/db6ebc00-2e4c-11e6-98ba-4c29c0edc45f.PNG)
11) Go to your maingroup, and add drew to your group, as an administrator member.
![](https://cloud.githubusercontent.com/assets/19668228/15941157/db7087c4-2e4c-11e6-987d-08aa44534712.PNG)
![](https://cloud.githubusercontent.com/assets/19668228/15941159/db740d54-2e4c-11e6-9401-9a94a1b97c15.PNG)
12)Success! Now you’re done, Drew has been gifted admin access to the main group, and now he has it in the subgroup as well.
![](https://cloud.githubusercontent.com/assets/19668228/15941163/db841104-2e4c-11e6-8658-b2570fe33192.PNG)

This is the link to the directory
[sample-2016-06-09T15-02-39.mysql.gz](https://github.com/Johns2MW/drupal-demonstration/files/307745/sample-2016-06-09T15-02-39.mysql.gz)
