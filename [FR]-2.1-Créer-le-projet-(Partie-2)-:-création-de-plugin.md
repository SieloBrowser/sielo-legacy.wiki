# Créer le projet (Partie 2) : création de plugin
## Créer l'interface
Une fois que vous avez votre projet de prêt, il va falloir y mettre un interface à Sielo. C'est cette classe qui permettra la communication avec le navigateur et elle doit hériter à la fois de `QObject` et de `PluginInterface`.

### Code de base de l'interface
*MyPlugin.hpp*
```cpp
#include "Plugins/PluginInterface.hpp"

#include <QObject>

namespace Sn
{
class MyPlugin: public QObject, public PluginInterface {
	Q_OBJECT
        Q_INTERFACES(Sn::PluginInterface)
	Q_PLUGIN_METADATA(IID "com.me.MyPlugin")

public:
	MyPlugin();

	PluginProp pluginProp();
	void init(InitState state, const QString& settingsPath);
	void unload();
	bool testPlugin();
};
}
```
*MyPlugin.cpp*
```cpp
#include "MyPlugin.hpp"

#include "Application.hpp"

MyPlugin::MyPlugin()
{
	// Empty
}

PluginProp MyPlugin::pluginProp()
{
	PluginProp props{};

	props.name = "My Plugin";
	props.info = "Short plugin description";
	props.desc = "Plugin description";
	props.version = "1.0.0";
	props.author = "Victor DENIS <victordenis01@gmail.com";
	props.hasSettings = false;

	return props;
}

void MyPlugin::init(InitState state, const QString& settingsPath)
{
	// ...
}

void MyPlugin::unload()
{
	// ...
}

bool MyPlugin::testPlugin()
{
	return Application::currentVersion == "1.17.04";
}
```
### Décomposons