# 🪣 Présentation 

![workflow.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/workflow.png?raw=true)

**Texture Diffusion** est un plugin Blender dont le but est de générer une texture de très haute qualité et sur un maximum de surface du mesh grâce à **Stable Diffusion**.

> ⚠️ Stable Diffusion n’est pas intégré au plugin. Il est conseillé d’installer et de ce familiariser avec Stable Diffusion et ControlNet avant d’utiliser le plugin. Ce sont des logiciels **open source** et **gratuit** !

### Prérequis 

Version de Blender : 
* 3.3

Pour installer Stable Diffusion et ControlNet vous pouvez lire cette page :

[Use Stable diffusion and ControlNet ‐ French](https://github.com/adriflex/Textures_diffusion/wiki/Use-Stable-diffusion-and-ControlNet-%E2%80%90-French)

### Installation

Aller à  `Edit > Preferences > Addons > Install` et selectionner le fichier .zip.

Pour en savoir plus : [Blender manual - Add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html)

### Avertissement

Attention veuillez lire cette page avant d'utiliser ce plugin : [Disclaimer](https://github.com/adriflex/Textures_diffusion/wiki/Disclamer-%E2%80%90-French)

# 🧭 Workflow Overview

## 1. Créer une scène de projection

![projection scene](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/projection_scene.png?raw=true)

La première étape consiste à créer une images avec plusieurs vues du mesh pour guider la génération via ControlNet. Le bouton create Create new projection scene. Copie l’objet sélectionné dans une nouvelle scène pour créer cette image.

👆 Prérequis : 

* Il faut que l’objet soit unwrap dans “UV maps” dans un seul UDIM. L’objet peut avoir un modifier subdivisions surface.

* Veillez à ce que le mesh soit le plus clean possible. Faites un reset transform, supprimez les materials.

💡 Astuces : 

* Essayer de placer les copies du mesh de manière à se qu'on voient le maximum de surface depuis la caméra. 

* Pour les points de vues les plus importants, mettez le mesh en plus grand pour avoir une meilleur résolution. 

## 2. Exporter les maps pour ControlNet

![Render ref](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/Render_ref_img.png?raw=true)

Une fois la scène prête. Le bouton Render ref images permet de rendre des images pour ControlNet. Une option permet de choisir : Normal, Depth, Beauty. 

Toutes les images sont enregistrés dans un fichier créé à côté du fichier .blend.

Une des maps **Normal** ou **Depth** seule peut suffire pour ControlNet. 

> 💡 La map **Beauty** rend une image de l’objet dans un éclairage neutre, **on peut ajouter une texture pour guider le générateur en img to img**.

## 3. Baker les masks et les uvs

Cette étape créé des masques et des UVs projetés du point de vue de la camera pour chaque meshes pour permettre l’assemblage des différentes projection. 

![Masks generated](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/Masks_generated.png?raw=true)

Le bake des masks produits :

* une map noir et blanc de toute la surface visible depuis le point de vue de la caméra (camera occlusion)
* une map noir et blanc décrivant si la surface est perpendiculaire ou non à l’axe de la caméra (facing).

![transfer uvs](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/transfer_uvs.png?raw=true)

La **projection des uvs** produit des nouveaux sets d’UVs layers avec une projection depuis la caméra (project from camera).

![mask settings](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mask_settings.png?raw=true)

L’option **symmetry** produit les Masks et les projections d’UVs pour les deux côtés de l’objet. À utiliser uniquement si l’objet est symétrique. Ainsi la génération d’un côté de l’objet pourra être symétrisé. Ce qui permet de couvrir plus de surface.

## 4. Générer les images sur Stable Diffusion et ControlNet

![Stable diffusion gen](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/stable_diff_gen.png?raw=true)

Je ne vais pas trop développer cette étape, beaucoup de tutoriel existe sur Youtube pour générer des images avec Stable Diffusion.

L’idée et de générer une image en mettant une des images de référence dans ControlNet. 
Puis faire un upscale (qui peut encore être guidé par ControlNet).

Pour installer Stable Diffusion et ControlNet vous pouvez lire cette page :

[🗎 Use Stable diffusion and ControlNet ‐ French](https://github.com/adriflex/Textures_diffusion/wiki/Use-Stable-diffusion-and-ControlNet-%E2%80%90-French)

> 💎 L’upscale peut permettre de produire des textures de très grande résolution.

> 💡 Il faut garder à l’esprit que plus l’objet a **une silhouette lisible**, plus Stable Diffusion pourra générer une image intéressante. En plus du prompt, la forme du mesh est importante. 

## 5. Créer une scène de shading et régler la projection 

![create_shading_scene](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/create_shading_scene.png?raw=true)

Une fois que l’on a trouvé une image qui nous plaît, on peut renseigner sont chemin dans le champ **img gen** puis cliquer sur **create new shading scene**.

Cette nouvelle scène va permettre de régler et corriger finement l’assemblage de la nouvelle texture. Puis de baker la texture final.

La collection **projection tweaks** on peut replacer la projection avec précision, au cas où la génération n’ai pas respecté exactement la forme du mesh.

Et avec la collection **breakdown** on va pouvoir régler les différents masks et même créer un mask custom.


### La collection projection tweaks

![tweak_proj](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/tweak_proj.gif?raw=true)

Dans cette collection on a une copie de la scène de protection. Cette fois ci avec la texture projeté à travers la caméra via un **modifier uv project**.

Le but est de déformer manuellement la géométrie pour correspondre à la projection. Puis de recréer une projection d’UV et de transférer ces nouveaux set d’UVs layer dans le mesh principale.

> ⚠️ Finalement le but n’est pas de déformer l’objet mais bien les uvs de projections pour que la texture s’aligne parfaitement sur les formes de l’objet.

En sélectionnant un des mesh un bouton **Edit tweaks** apparaît.

Il permet de basculer en mode edit mode et en texture view. On peut déplacer la géométrie pour la faire correspondre à l’image généré.

Une fois le réglage effectué on peut cliquer sur **Transfer tweaks**. **Cela projette le mesh déformé dans les UVs puis transfert ces UVs sur le mesh final.**

### La collection breakdown

![breakdown_coll](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/breakdown_coll.gif?raw=true)

Dans celle-ci se situe des copies de l’objet pour chaque points de vues créés dans la scène de projection. 

Chacun de ces objets a un shader avec un node group dans lequel on peut :

* Activer/Désactiver la symétrie

![mirror_on-off](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mirror_on-off.gif?raw=true)

* Changer le fondu de la symétrie

![mirror_size](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mirror_size.gif?raw=true)

* Ajuster le mask de facing

![facing_mask_tweaks](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/facing_mask_tweaks.gif?raw=true)

Lorsque l’on sélectionne un objet, le bouton **Paint custom mask** apparaît, il permet d'entrer directement en mode **Texture paint** pour peindre ce que l’on veut effacer ou non de cette projection.

![paint_custom_mask.gif](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/paint_custom_mask.gif?raw=true)

Tout ces réglages sont dans un custom group qui est instancier dans le shader du mesh principal dans la collection **Final assembly**.

![projection_settings_instance.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/projection_settings_instance.png?raw=true)

Enfin on peut boucher les trous restants en peignant les vertex colors qui seront "en dessous" de toutes les projections.

![vertex_paint.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/vertex_paint.png?raw=true) 

## 6. Baker la texture final

Une fois le réglage finalisé, on peut baker l’ensemble dans une image. On peut choisir la taille et baker. 

![bake_texture.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/bake_texture.png?raw=true)

> 💡 Dans l'alpha de l'image est enregistré un masque des zones couvertes par la projection. Si on répète le processus, il peut être utilisé pour combiner plusieurs bake. On peut du coup texturer un model complexe en plusieurs fois.





