# nativeui.CreateMenu

🇫🇷 Création d'un menu

- Vous pouvez créer un menu ainsi

```lua
local menu = nativeui.CreateMenu:new({
    id = 'my_menu',
    title = 'Mon menu',
    subtitle = 'Selected',
    name = 'Menu menu exemple', -- name of menu per default is id (util later for tool to see all menu created)
})
```

## menu:Opened

- Cette méthode est une fois quand le menu est ouvert

```lua
function menu:Opened()
    print(self.id .. ' is opened, and name of this menu is : '..self.name)
end
```

## menu:Closed

- Cette méthode est joué une fois quand le menu est fermé

```lua
function menu:Closed()
    print(self.id .. ' is closed, and name of this menu is : '..self.name)
    self.canPrint = false
end
```

## menu:IsVisible

- Cette méthode est joué quand le menu est ouvert, c'est une boucle qui permet d'y mettre ses élements (Items & Panels)
- La méthode pour structure les élements est ``menu:Elements``

```lua
function menu:IsVisible()
    self:Elements(function(Item)

    end, function(Panel)

    end)
end
```


🇬🇧 Create Menu
