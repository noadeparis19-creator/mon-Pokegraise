<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pokégraise</title>
<style>
  :root {
    --rouge: #d62839;
    --rouge-fonce: #8f1522;
    --ecran: #e9efe3;
    --encre: #1f2a24;
    --carte: #ffffff;
    --trait: #c9d3c0;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: "Trebuchet MS", "Segoe UI", system-ui, sans-serif;
    background: var(--ecran);
    color: var(--encre);
  }
  header {
    background: var(--rouge);
    border-bottom: 6px solid var(--rouge-fonce);
    padding: 16px 20px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 14px;
    justify-content: space-between;
  }
  header h1 { margin: 0; color: #fff; font-size: 1.8rem; letter-spacing: 0.5px; }
  .outils { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  header input[type="search"] {
    font: inherit;
    padding: 10px 14px;
    border: 3px solid var(--rouge-fonce);
    border-radius: 999px;
    width: min(260px, 100%);
    background: #fff;
  }
  .bouton {
    font: inherit;
    padding: 10px 16px;
    border: 3px solid var(--rouge-fonce);
    border-radius: 999px;
    background: #fff;
    color: var(--rouge-fonce);
    font-weight: bold;
    cursor: pointer;
  }
  .bouton.plein { background: var(--rouge-fonce); color: #fff; }
  .bouton:disabled { opacity: 0.6; cursor: wait; }
  .bouton:focus-visible, input:focus-visible { outline: 3px solid #ffd166; }
  .pseudo { color: #fff; }
  [hidden] { display: none !important; }
  main { max-width: 1100px; margin: 0 auto; padding: 24px 16px 48px; }
  .grille {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 16px;
  }
  .carte {
    background: var(--carte);
    border: 2px solid var(--trait);
    border-radius: 14px;
    padding: 10px;
    cursor: pointer;
    text-align: left;
    font: inherit;
    color: inherit;
  }
  .carte:hover, .carte:focus-visible { border-color: var(--rouge); outline: none; }
  .photo {
    aspect-ratio: 1 / 1;
    border-radius: 8px;
    background: #dfe7d8;
    display: grid;
    place-items: center;
    overflow: hidden;
    font-size: 2.4rem;
    color: #8a9a85;
  }
  .photo img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .numero { margin: 10px 0 0; font-weight: bold; color: var(--rouge); }
  .nom { margin: 2px 0 0; overflow-wrap: anywhere; }
  .message { text-align: center; padding: 40px 0; color: #5d6b58; }

  dialog {
    border: none;
    border-radius: 16px;
    padding: 0;
    width: min(480px, 92vw);
    background: var(--carte);
    color: var(--encre);
  }
  dialog::backdrop { background: rgba(20, 30, 24, 0.6); }
  .contenu { padding: 20px; }
  .contenu h2 { margin: 0 0 12px; }
  .champ { display: block; margin: 0 0 12px; font-weight: bold; }
  .champ input {
    display: block;
    width: 100%;
    margin-top: 4px;
    font: inherit;
    font-weight: normal;
    padding: 10px 12px;
    border: 2px solid var(--trait);
    border-radius: 10px;
  }
  .erreur { color: #b00020; margin: 0 0 12px; }
  .info { color: #2d6a3e; margin: 0 0 12px; }
  .actions { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  .lien {
    font: inherit;
    background: none;
    border: none;
    color: var(--rouge-fonce);
    text-decoration: underline;
    cursor: pointer;
    padding: 4px 0;
  }
  .fiche-photo { aspect-ratio: 4 / 3; background: #111; display: grid; place-items: center; font-size: 4rem; color: #8a9a85; }
  .fiche-photo img { width: 100%; height: 100%; object-fit: contain; }
  .fiche-texte { padding: 16px 20px 20px; }
  .fiche-texte h2 { margin: 0; overflow-wrap: anywhere; }
  .fiche-texte p { margin: 6px 0 14px; color: #4b5a47; }
</style>
</head>
<body>

<header>
  <h1>Pokégraise</h1>
  <div class="outils">
    <input id="recherche" type="search" placeholder="Chercher un numéro ou un nom" aria-label="Chercher un numéro ou un nom">
    <span id="pseudo" class="pseudo" hidden></span>
    <button id="btnAjouter" class="bouton plein" type="button">Ajouter une photo</button>
    <button id="btnConnexion" class="bouton" type="button">Se connecter</button>
    <button id="btnDeconnexion" class="bouton" type="button" hidden>Se déconnecter</button>
  </div>
</header>

<main>
  <div id="grille" class="grille"></div>
  <p id="message" class="message" hidden></p>
</main>

<!-- Fenêtre : connexion / inscription -->
<dialog id="dlgAuth">
  <div class="contenu">
    <h2 id="authTitre">Se connecter</h2>
    <form id="formAuth">
      <label class="champ" id="champPseudo" hidden>Pseudo (affiché sous tes photos)
        <input id="authPseudo" type="text" maxlength="30" autocomplete="nickname">
      </label>
      <label class="champ">Adresse e-mail
        <input id="authEmail" type="email" required autocomplete="email">
      </label>
      <label class="champ">Mot de passe (6 caractères minimum)
        <input id="authMdp" type="password" minlength="6" required autocomplete="current-password">
      </label>
      <p id="authErreur" class="erreur" hidden></p>
      <p id="authInfo" class="info" hidden></p>
      <div class="actions">
        <button id="authValider" class="bouton plein" type="submit">Se connecter</button>
        <button id="authAnnuler" class="bouton" type="button">Annuler</button>
      </div>
    </form>
    <p><button id="authBascule" class="lien" type="button">Pas encore de compte ? Créer un compte</button></p>
  </div>
</dialog>

<!-- Fenêtre : ajouter une photo -->
<dialog id="dlgAjout">
  <div class="contenu">
    <h2>Ajouter une photo</h2>
    <form id="formAjout">
      <label class="champ">Nom de la photo
        <input id="ajoutNom" type="text" maxlength="60" required>
      </label>
      <label class="champ">Photo
        <input id="ajoutFichier" type="file" accept="image/*" required>
      </label>
      <p id="ajoutErreur" class="erreur" hidden></p>
      <div class="actions">
        <button id="ajoutValider" class="bouton plein" type="submit">Envoyer</button>
        <button id="ajoutAnnuler" class="bouton" type="button">Annuler</button>
      </div>
    </form>
  </div>
</dialog>

<!-- Fenêtre : fiche d'une photo -->
<dialog id="dlgFiche">
  <div id="fichePhoto" class="fiche-photo"></div>
  <div class="fiche-texte">
    <h2 id="ficheTitre"></h2>
    <p id="ficheAuteur"></p>
    <button id="ficheFermer" class="bouton plein" type="button">Fermer</button>
  </div>
</dialog>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.58.0/dist/umd/supabase.min.js"></script>
<script>
  // ---------- Connexion à Supabase ----------
  const SUPABASE_URL = "https://ctxwxiyixqtnrnncdqoe.supabase.co";
  const SUPABASE_CLE = "sb_publishable_QCfUTdOLVDNLEY9N5NtqDA_bnmY-7of";
  const BUCKET = "photos";
  const TAILLE_MAX = 1280; // les photos sont réduites à cette taille avant l'envoi

  let supa = null;
  try {
    supa = window.supabase.createClient(SUPABASE_URL, SUPABASE_CLE);
  } catch (e) {
    console.error(e);
  }

  const $ = function (id) { return document.getElementById(id); };
  let toutes = [];      // toutes les photos chargées
  let utilisateur = null;
  let modeInscription = false;

  function formaterNumero(n) { return "#" + String(n).padStart(3, "0"); }

  function afficherMessage(texte) {
    $("message").textContent = texte || "";
    $("message").hidden = !texte;
  }

  function urlImage(chemin) {
    return supa.storage.from(BUCKET).getPublicUrl(chemin).data.publicUrl;
  }

  function creerImage(p) {
    const img = document.createElement("img");
    img.src = urlImage(p.image_path);
    img.alt = p.nom;
    img.loading = "lazy";
    img.onerror = function () { this.replaceWith(document.createTextNode("?")); };
    return img;
  }

  // ---------- Affichage de la grille ----------
  function afficher(liste) {
    const grille = $("grille");
    grille.innerHTML = "";
    if (toutes.length === 0) {
      afficherMessage("Il n'y a pas encore de photo. Connecte-toi et ajoute la première !");
      return;
    }
    afficherMessage(liste.length === 0 ? "Aucune photo ne correspond à ta recherche." : "");
    liste.forEach(function (p) {
      const carte = document.createElement("button");
      carte.className = "carte";
      carte.type = "button";

      const cadre = document.createElement("div");
      cadre.className = "photo";
      cadre.appendChild(creerImage(p));

      const num = document.createElement("p");
      num.className = "numero";
      num.textContent = formaterNumero(p.id);

      const nom = document.createElement("p");
      nom.className = "nom";
      nom.textContent = p.nom;

      carte.append(cadre, num, nom);
      carte.addEventListener("click", function () { ouvrirFiche(p); });
      grille.appendChild(carte);
    });
  }

  function filtrer() {
    const t = $("recherche").value.trim().toLowerCase().replace("#", "");
    afficher(toutes.filter(function (p) {
      return p.nom.toLowerCase().includes(t) ||
             p.auteur.toLowerCase().includes(t) ||
             String(p.id).padStart(3, "0").includes(t);
    }));
  }

  async function charger() {
    if (!supa) { afficherMessage("Impossible de contacter la base de données."); return; }
    const r = await supa.from("photos").select("*").order("id", { ascending: true });
    if (r.error) {
      afficherMessage("Impossible de charger les photos. Réessaie dans un instant.");
      return;
    }
    toutes = r.data;
    filtrer();
  }

  function ouvrirFiche(p) {
    const cadre = $("fichePhoto");
    cadre.innerHTML = "";
    cadre.appendChild(creerImage(p));
    $("ficheTitre").textContent = formaterNumero(p.id) + " · " + p.nom;
    $("ficheAuteur").textContent = "Ajoutée par " + p.auteur;
    $("dlgFiche").showModal();
  }

  // ---------- Compte ----------
  function majBarre() {
    const connecte = !!utilisateur;
    $("btnConnexion").hidden = connecte;
    $("btnDeconnexion").hidden = !connecte;
    $("pseudo").hidden = !connecte;
    if (connecte) {
      const meta = utilisateur.user_metadata || {};
      $("pseudo").textContent = meta.pseudo || utilisateur.email;
    }
  }

  function reglerModeAuth(inscription) {
    modeInscription = inscription;
    $("authTitre").textContent = inscription ? "Créer un compte" : "Se connecter";
    $("authValider").textContent = inscription ? "Créer mon compte" : "Se connecter";
    $("champPseudo").hidden = !inscription;
    $("authPseudo").required = inscription;
    $("authMdp").autocomplete = inscription ? "new-password" : "current-password";
    $("authBascule").textContent = inscription
      ? "J'ai déjà un compte : me connecter"
      : "Pas encore de compte ? Créer un compte";
    $("authErreur").hidden = true;
    $("authInfo").hidden = true;
  }

  function ouvrirAuth(inscription) {
    reglerModeAuth(inscription);
    $("dlgAuth").showModal();
  }

  function traduireErreur(m) {
    const t = (m || "").toLowerCase();
    if (t.includes("invalid login")) return "E-mail ou mot de passe incorrect.";
    if (t.includes("already registered")) return "Cette adresse e-mail a déjà un compte. Connecte-toi.";
    if (t.includes("password")) return "Le mot de passe doit contenir au moins 6 caractères.";
    if (t.includes("rate limit")) return "Trop d'essais. Attends quelques minutes puis réessaie.";
    if (t.includes("not confirmed")) return "Confirme d'abord ton adresse e-mail grâce au message reçu.";
    return "Une erreur est survenue. Réessaie.";
  }

  $("formAuth").addEventListener("submit", async function (e) {
    e.preventDefault();
    $("authErreur").hidden = true;
    $("authInfo").hidden = true;
    $("authValider").disabled = true;
    const email = $("authEmail").value.trim();
    const mdp = $("authMdp").value;
    try {
      if (modeInscription) {
        const pseudo = $("authPseudo").value.trim();
        const r = await supa.auth.signUp({ email: email, password: mdp, options: { data: { pseudo: pseudo } } });
        if (r.error) throw r.error;
        if (!r.data.session) {
          $("authInfo").textContent = "Compte créé ! Ouvre l'e-mail de confirmation que tu as reçu, puis reviens te connecter.";
          $("authInfo").hidden = false;
          return;
        }
      } else {
        const r = await supa.auth.signInWithPassword({ email: email, password: mdp });
        if (r.error) throw r.error;
      }
      $("dlgAuth").close();
      $("formAuth").reset();
    } catch (err) {
      $("authErreur").textContent = traduireErreur(err.message);
      $("authErreur").hidden = false;
    } finally {
      $("authValider").disabled = false;
    }
  });

  $("authBascule").addEventListener("click", function () { reglerModeAuth(!modeInscription); });
  $("authAnnuler").addEventListener("click", function () { $("dlgAuth").close(); });
  $("btnConnexion").addEventListener("click", function () { ouvrirAuth(false); });
  $("btnDeconnexion").addEventListener("click", function () { supa.auth.signOut(); });

  // ---------- Ajout d'une photo ----------
  $("btnAjouter").addEventListener("click", function () {
    if (!utilisateur) { ouvrirAuth(true); return; }
    $("ajoutErreur").hidden = true;
    $("dlgAjout").showModal();
  });
  $("ajoutAnnuler").addEventListener("click", function () { $("dlgAjout").close(); });

  async function reduireImage(fichier) {
    const bmp = await createImageBitmap(fichier, { imageOrientation: "from-image" });
    const echelle = Math.min(1, TAILLE_MAX / Math.max(bmp.width, bmp.height));
    const canvas = document.createElement("canvas");
    canvas.width = Math.round(bmp.width * echelle);
    canvas.height = Math.round(bmp.height * echelle);
    canvas.getContext("2d").drawImage(bmp, 0, 0, canvas.width, canvas.height);
    return new Promise(function (ok, ko) {
      canvas.toBlob(function (b) { b ? ok(b) : ko(new Error("conversion")); }, "image/jpeg", 0.82);
    });
  }

  $("formAjout").addEventListener("submit", async function (e) {
    e.preventDefault();
    const erreur = $("ajoutErreur");
    erreur.hidden = true;
    const fichier = $("ajoutFichier").files[0];
    const nom = $("ajoutNom").value.trim();
    if (!fichier || !nom) return;
    $("ajoutValider").disabled = true;
    $("ajoutValider").textContent = "Envoi en cours…";
    try {
      let blob;
      try { blob = await reduireImage(fichier); }
      catch (x) { throw new Error("Ce fichier n'est pas une image lisible (essaie un JPG ou un PNG)."); }

      const chemin = utilisateur.id + "/" + Date.now() + ".jpg";
      const up = await supa.storage.from(BUCKET).upload(chemin, blob, { contentType: "image/jpeg" });
      if (up.error) throw new Error("L'envoi de la photo a échoué. Réessaie.");

      const meta = utilisateur.user_metadata || {};
      const auteur = (meta.pseudo || utilisateur.email.split("@")[0]).slice(0, 30);
      const ins = await supa.from("photos").insert({ nom: nom, auteur: auteur, image_path: chemin });
      if (ins.error) throw new Error("La photo est envoyée mais n'a pas pu être enregistrée. Réessaie.");

      $("dlgAjout").close();
      $("formAjout").reset();
      await charger();
    } catch (err) {
      erreur.textContent = err.message;
      erreur.hidden = false;
    } finally {
      $("ajoutValider").disabled = false;
      $("ajoutValider").textContent = "Envoyer";
    }
  });

  // ---------- Divers ----------
  $("ficheFermer").addEventListener("click", function () { $("dlgFiche").close(); });
  ["dlgFiche", "dlgAuth", "dlgAjout"].forEach(function (id) {
    $(id).addEventListener("click", function (e) { if (e.target === this) this.close(); });
  });
  $("recherche").addEventListener("input", filtrer);

  // ---------- Démarrage ----------
  if (supa) {
    supa.auth.onAuthStateChange(function (evenement, session) {
      utilisateur = session ? session.user : null;
      majBarre();
    });
    supa.auth.getSession().then(function (r) {
      utilisateur = r.data.session ? r.data.session.user : null;
      majBarre();
    });
  }
  majBarre();
  charger();
</script>
</body>
</html>
