# 🪣 Présentation 

![](https://github.com/adriflex/Wiki_images/blob/main/workflow.png?raw=true)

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

![](https://github.com/adriflex/Wiki_images/blob/main/projection_scene.png?raw=true)

La première étape consiste à créer une images avec plusieurs vues du mesh pour guider la génération via ControlNet. Le bouton create Create new projection scene. Copie l’objet sélectionné dans une nouvelle scène pour créer cette image.

👆 Prérequis : 

* Il faut que l’objet soit unwrap dans “UV maps” dans un seul UDIM. L’objet peut avoir un modifier subdivisions surface.

* Veillez à ce que le mesh soit le plus clean possible. Faites un reset transform, supprimez les materials.

💡 Astuces : 

* Essayer de placer les copies du mesh de manière à se qu'on voient le maximum de surface depuis la caméra. 

* Pour les points de vues les plus importants, mettez le mesh en plus grand pour avoir une meilleur résolution. 

## 2. Exporter les maps pour ControlNet

![](https://github.com/adriflex/Wiki_images/blob/main/Render_ref_img.png?raw=true)

Une fois la scène prête. Le bouton Render ref images permet de rendre des images pour ControlNet. Une option permet de choisir : Normal, Depth, Beauty. 

Toutes les images sont enregistrés dans un fichier créé à côté du fichier .blend.

Une des maps **Normal** ou **Depth** seule peut suffire pour ControlNet. 

> 💡 La map **Beauty** rend une image de l’objet dans un éclairage neutre, **on peut ajouter une texture pour guider le générateur en img to img**.

## 3. Baker les masks et les uvs

Cette étape créé des masques et des UVs projetés du point de vue de la camera pour chaque meshes pour permettre l’assemblage des différentes projection. 

![Masks generated](https://github.com/adriflex/Wiki_images/blob/main/Masks_generated.png?raw=true)

Le bake des masks produits :

* une map noir et blanc de toute la surface visible depuis le point de vue de la caméra (camera occlusion)
* une map noir et blanc décrivant si la surface est perpendiculaire ou non à l’axe de la caméra (facing).

La **projection des uvs** produits des nouveaux sets d’UVs layers avec une projection depuis la caméra (project from camera).

![](https://github.com/adriflex/Wiki_images/blob/main/mask_settings.png?raw=true)

L’option **symmetry** produit les Masks et les projections d’UVs pour les deux côtés de l’objet. À utiliser uniquement si l’objet est symétrique. Ainsi la génération d’un côté de l’objet pourra être symétrisé. Ce qui permet de couvrir plus de surface.

## 4. Générer les images sur Stable Diffusion et ControlNet

![](https://github.com/adriflex/Wiki_images/blob/main/stable_diff_gen.png?raw=true)

Je ne vais pas trop développer cette étape, beaucoup de tutoriel existe sur Youtube pour générer des images avec Stable Diffusion.

L’idée et de générer une image en mettant une des images de référence dans ControlNet. 
Puis faire un upscale (qui peut encore être guidé par ControlNet).

Pour installer Stable Diffusion et ControlNet vous pouvez lire cette page :

[🗎 Use Stable diffusion and ControlNet ‐ French](https://github.com/adriflex/Textures_diffusion/wiki/Use-Stable-diffusion-and-ControlNet-%E2%80%90-French)

> 💎 L’upscale peut permettre de produire des textures de très grande résolution.

## 5. Créer une scène de shading et régler la projection 

![create_shading_scene](https://github.com/adriflex/Textures_diffusion/assets/39615455/27e99838-517a-4658-af22-bfd184e8c560)

Une fois que l’on a trouvé une image qui nous plaît, on peut renseigner sont chemin dans le champ **img gen** puis cliquer sur **create new shading scene**.

Cette nouvelle scène va permettre de régler et corriger finement l’assemblage de la nouvelle texture. Puis de baker la texture final.

Pour cela, avec la collection **breakdown** on va pouvoir régler les différents masks et même créer un mask custom.

Et avec la collection **tweak projection** on peut replacer la projection précisément au cas où la génération n’ai pas respecté exactement la forme du mesh.


### La collection projection tweaks


Dans cette collection on a une copie de la scène de protection. Cette fois ci avec la texture projeté à travers la caméra via un modifier uv project.

Le but est de déformer manuellement la géométrie pour correspondre à la projection. Puis de recréer une projection d’UV et de transférer ces nouveaux set d’UVs layer dans le mesh principale.

> ⚠️ Finalement le but n’est pas de déformer l’objet mais les uvs de projections pour que la texture s’aligne parfaitement sur les formes de l’objet.

En sélectionnant un des mesh un bouton **Tweak projection** apparaît.

Il permet de basculer en mode edit mode et en texture view. On peut déplacer la géométrie pour la faire correspondre à l’image généré.

Une fois le réglage effectué on peut cliquer sur **transfer tweaked UV**. Cela crée un nouveau set d’UV layer avec la projection depuis la caméra et le transfert au mesh principal.

### La collection breakdown


Dans celle-ci se situe une copie de l’objet pour chaque point de vue créé dans la scène de protection. 

Chacun de ces objets à un shader avec un node group dans lequel on peut régler les map le **camera occlusion**, de **facing** et la **custom map**.

Lorsque l’on sélectionne un objet, le bouton **custom mask** apparaît, il permet de rentrer directement en mode texture paint pour peindre ce que l’on veut effacer ou non de cette projection.

On peut aussi régler si on veut symétriser la projection et le fondu entre les deux axes.

Tout ces réglages sont synchronisé avec le mesh principal dans la collection **assembly**.

## 6. Baker la texture final


Une fois le réglage finalisé, on peut baker l’ensemble dans une image. On peut choisir la taille et faire bake. Le plugin génère une image avec de la transparence dans les zones non couverte par cette diffusion de textures. 

Cela peut permettre d’envisager de répéter plusieurs fois le processus et de combiner ces images. Par exemple pour détailler davantage une zone ou bien texturer un object complexe.

> 💡Il faut garder à l’esprit que plus l’objet à une silhouette lisible plus stable diffusion pourra générer une image intéressante. Bien que le prompt aide à cela.


