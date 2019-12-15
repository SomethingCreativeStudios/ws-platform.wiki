# Pre Steps

* Download [yarn](https://yarnpkg.com/lang/en/docs/install/#windows-stable)
   * We do not use npm
* Clone all associated repos under [this project](https://github.com/users/SomethingCreativeStudios/projects/1)

# Setting up environment

* We currently do not publish pacakges anywhere. Therefore you will need to link to each package.
   * On each package not `ws-platform`, Run `yarn link`
   * On `ws-platform`, Run `yarn package-name`. Where package-name is the name of the package you want to link

# Helpful Notes

* In order to develop a package you will need to run `yarn watch` on the package. This will force any changes you make force the electron app to refresh