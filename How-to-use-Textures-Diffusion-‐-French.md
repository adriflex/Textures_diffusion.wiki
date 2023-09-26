# 🪣 Présentation 

![workflow.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/workflow.png?raw=true)

**Textures Diffusion** est un plugin pour Blender qui permet de coloriser et texturer un modèle 3D à partir d'images générés par **Stable Diffusion**.

### Prérequis 

Version de Blender : 
* 3.3


> ⚠️ Stable Diffusion n’est pas directement intégré au plugin. Il est conseillé de l'installer et de vous familiariser avec Stable Diffusion ainsi que ControlNet avant d’utiliser le plugin. 

Pour vous aider à installer Stable Diffusion et ControlNet, vous pouvez consulter cette page :

[Use Stable diffusion and ControlNet ‐ French](https://github.com/adriflex/Textures_diffusion/wiki/Use-Stable-diffusion-and-ControlNet-%E2%80%90-French)

### Installation

Aller à  `Edit > Preferences > Addons > Install` et selectionner le fichier .zip.

Pour en savoir plus : [Blender manual - Add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html)

### Avertissement

Veuillez lire attentivement cette page : [Disclaimer](https://github.com/adriflex/Textures_diffusion/wiki/Disclaimer-%E2%80%90-French)

# 🧭 Workflow Overview

## 1. Créer une scène de projection

La première étape consiste à créer une scène dans laquel nous disposons le model dans plusieurs angles pour guider la génération d'images. 

![projection scene](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/projection_scene.png?raw=true)

Sélectionnez l'objet et cliquez sur **"Create new projection scene"**. 

![Render ref](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/Render_ref_img.png?raw=true)

L'extention ControlNet de Stable Diffusion utilisera un rendu (au choix beauty, depth, normal) de cette scène pour générer une image. 

👆 Prérequis : 

* Il faut que l’objet soit unwrappé dans un seul UDIM. 

* L’objet peut avoir un modifier subdivisions surface.

* Effectuez un reset transform.

💡 Astuces : 

* Essayez de placer les copies du model de manière à ce qu'on voit le maximum de surface depuis la caméra (face, profil, dos etc.)

* Si besoin, vous pouvez créer d'autres copies du mesh.

* Pour les points de vues les plus importants, agrandissez le mesh pour obtenir une meilleure résolution.

* Les différentes projections seront superposés les unes sur les autres. Le premier mesh de la liste, le plus important, représente la projection qui sera au dessus. Les suivants seront en dessous et donc seront moins visible.

## 2. Exporter les maps pour ControlNet

Une fois la scène prête. Le bouton **"Render ref images"** permet de rendre des images pour ControlNet. 

Une option permet de choisir : Normal, Depth, Beauty.

Toutes les images sont enregistrées dans un dossier créé à côté du fichier .blend.

> 💡 La map **Beauty** génère une image de l’objet dans un éclairage neutre. On peut ajouter une "color texture" pour guider le générateur dans "img to img".

## 3. Baker les masks et les uvs

Cette étape crée des masques et des projections d'UVs depuis la camera pour chaque meshes afin de permettre l’assemblage des différentes projection. 

![Masks generated](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/Masks_generated.png?raw=true)

Le bake des masks produits :

* **Camera Occlusion mask : ** C'est la surface du model visible depuis la caméra.

* **Facing mask : ** C'est la surface du model qui est perpendiculaire à l’axe de la caméra.

![transfer uvs](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/transfer_uvs.png?raw=true)

Le bouton **Project uvs** produit de nouveaux UVs projeté depuis la vue caméra sur chaque mesh.

![mask settings](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mask_settings.png?raw=true)

Si le model est symétrique sur l'axe X on peut activer l’option **symmetry**. Ainsi les masques et les UVs seront générés pour chaque côté.

## 4. Générer les images sur Stable Diffusion et ControlNet

![Stable diffusion gen](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/stable_diff_gen.png?raw=true)

De nombreuses techniques existent et de nouvelles apparaissent régulièrement pour générer des images avec Stable Diffusion. Je vous encourage donc à faire vos propres recherches.

L’idée est de générer une image décrite par un prompt ainsi qu'une ou plusieurs images de références lu par ControlNet, puis de réaliser un **upscale** de l'image.

Pour vous guider vous pouvez vous référer à cette page :

[🗎 Use Stable diffusion and ControlNet ‐ French](https://github.com/adriflex/Textures_diffusion/wiki/Use-Stable-diffusion-and-ControlNet-%E2%80%90-French)

> 💎 L’upscale est un outil précieux car il peut permettre de produire des textures de très grande résolution.

> 💡 Il faut garder à l’esprit que plus la **silhouette de l'objet est lisible**, plus Stable Diffusion pourra générer une image pertinente. L'apparence du model à une incidence directe sur le résultat.

## 5. Créer une scène de shading et régler la projection 

![create_shading_scene](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/create_shading_scene.png?raw=true)

Une fois que l’on a trouvé une image qui nous plaît, on peut renseigner son chemin dans le champ **img gen** puis cliquer sur **create new shading scene**.

Cette nouvelle scène va permettre de régler et corriger finement l’assemblage de la nouvelle texture, puis de "baker" la texture final.

Dans la collection **"projection tweaks"** on peut replacer la projection avec précision, au cas où la génération n’ait pas respecté exactement la forme du mesh.

Et avec la collection **"breakdown"** on va pouvoir régler les différents masks et même créer un masque personnalisé.


### La collection Projection tweaks

![tweak_proj](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/tweak_proj.gif?raw=true)

Dans cette collection, nous avons une copie de la scène de protection. Cette fois-ci avec la texture projetée à travers la caméra via un **modifier UV project**.

Le but est de déformer manuellement la géométrie pour correspondre à la projection. Puis de recréer une projection des UVs et de transférer ces nouveaux UVs dans le mesh principal.

> ⚠️ Finalement, le but n’est pas de déformer l’objet, mais plutôt les UVs de projection pour que la texture s’aligne parfaitement sur les formes de l’objet.

En sélectionnant un des mesh, un bouton **"Edit tweaks"** apparaît.

Il permet de basculer en mode **Edit Mode** et en **Texture View**. On peut déplacer la géométrie pour la faire correspondre à l’image généré.

Une fois le réglage effectués on peut cliquer sur **Transfer tweaks**. **Cela projette le mesh déformé dans les UVs puis transfère ces UVs sur le mesh final.**

### La collection Breakdown

![breakdown_coll](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/breakdown_coll.gif?raw=true)

Dans celle-ci, se situent des copies de l’objet pour chaque point de vue créé dans la scène de projection. 

Chacun de ces objets a un shader avec un node group dans lequel on peut :

* Activer/Désactiver la symétrie

![mirror_on-off](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mirror_on-off.gif?raw=true)

* Changer le fondu de la symétrie

![mirror_size](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/mirror_size.gif?raw=true)

* Ajuster le masque de facing

![facing_mask_tweaks](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/facing_mask_tweaks.gif?raw=true)

Lorsque l’on sélectionne un objet, le bouton **Paint custom mask** apparaît, il permet d'entrer directement en mode **Texture paint** pour peindre ce que l’on veut effacer ou non de cette projection.

![paint_custom_mask.gif](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/paint_custom_mask.gif?raw=true)

Tout ces réglages sont dans un custom group qui est instancié dans le shader du mesh principal dans la collection **Final assembly**.

![projection_settings_instance.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/projection_settings_instance.png?raw=true)

Enfin, on peut boucher les trous restants en peignant les vertex colors qui seront "en dessous" de toutes les projections.

![vertex_paint.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/vertex_paint.png?raw=true) 

## 6. Baker la texture final

Une fois le réglage finalisé, on peut choisir la taille de l'image puis baker l’ensemble.

![bake_texture.png](https://github.com/adriflex/wiki_texture_diffusion_images/blob/main/bake_texture.png?raw=true)

> 💡 Dans l'alpha de l'image, est enregistré un masque des zones couvertes par la projection. Si on répète le processus, il peut être utilisé pour combiner plusieurs bake. On peut du coup texturer un model complexe en plusieurs fois.





