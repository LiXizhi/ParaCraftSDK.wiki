## Welcome to the ParaCraftSDK wiki

#### ParaCraftSDK Introduction
ParacraftSDK is the software development environment for [Paracraft](http://www.paracraft.cn). Although Paracraft is mainly for education, NPL/ParacraftSDK allows for serious software development (see also [feature list](ParacraftFeatures)). With ParacraftSDK, one can create plugins(mod) for paracraft, or standalone applications that can be published to PC/Web/Android/iOS for free. 

#### Getting Started
   * [All-in-one Tutorial](https://github.com/LiXizhi/NPLRuntime/wiki/TutorialParacraftMod)
   * [NPL language Guide](https://github.com/LiXizhi/NPLRuntime/wiki): Paracraft in written 100% in NPL.
   * [[ParacraftSDK Overview|GettingStarted]]

#### Tutorials
   * [All-in-one Tutorial](https://github.com/LiXizhi/NPLRuntime/wiki/TutorialParacraftMod)
   * [simple plugin tutorial](TutorialSimplePlugin)
   * [simple app tutorial](TutorialSimpleApp)

#### Samples
Here is a list of user created paracraft plugins. All of them are open source. They are a great way to learn ParacraftSDK.
   * [[ParacraftPlugins]]

#### Deploy your software & Rebranding
We suggest you upload your mod in [[ParacraftPlugins]], so that every paracraft users can see and install them directly from the software. However, if you want to redistribute paracraft as a branded and stand-alone software, please read our [Free License File](License) and see the [Rebranding Guide](Rebranding). Rebranding allows you to change paracraft's login or setup user interface when distributing your software.

#### Directories In Installation Folder
   * ./samples: 		Samples/templates, there may be a separate start.bat under each folder
   * ./redist: 			redistributable runtime environment of Paracraft.
   * ./src:			paracraft/NPL source code reference
   * ./_apps:			user created applications and a few app samples.
   * ./_mod:			user created plugins and a few plugin samples.

#### bin files
   * ./bin/Start.bat		start paracraft in redist folder
   * ./bin/CreateParacraftApp.bat      create a new application project
   * ./bin/CreateParacraftMod.bat      create a new paracraft plugin project
