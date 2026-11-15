<html><head></head><body><h1>Editing and Matching</h1>
<p>These features change details on your Audiobookshelf server, so they appear only for accounts allowed to edit: the root user, admins, or users with the <strong>Update</strong> permission.</p>
<h2>Editing a book</h2>
<p>On a book's page, click <strong>Edit</strong> to change the title, subtitle, authors, narrators, series (with book number), year, publisher, genres and description. Changes are saved to your server, so every app sees them.</p>
<h2>Matching a book</h2>
<p><strong>Match</strong> searches online metadata providers and fills in details and the cover for you:</p>
<ul>
<li>Audible (US)</li>
<li>Audible (UK)</li>
<li>Google Books</li>
<li>Open Library</li>
<li>iTunes</li>
</ul>
<p>Pick a provider, check the search results, and choose the right one.</p>
<p>Searches can take up to 30 seconds. If a provider is slow or busy (this can happen after a lot of lookups), Lectern says so in plain words; try again in a few minutes or pick another provider.</p>
<h3>When the exact title isn't found</h3>
<p>If a search finds nothing, Lectern automatically looks for <strong>possible matches</strong> with:</p>
<ul>
<li><strong>a cleaned-up title</strong>: codes like <code>(SW-025)</code>, <code>(Unabridged)</code> and <code>Book 3</code> removed, and the part before or after a colon tried on its own;</li>
<li><strong>a cleaned-up author</strong>: just the main author, without narrators, roles or extra names;</li>
<li><strong>the same author and a similar title</strong>, for books listed under a different title online.</li>
</ul>
<p>Each suggestion shows how close it is (<em>Close</em>, <em>Possible</em> or <em>Loose match</em>) and how it was found. Pick one to review it as usual, or close the window and nothing changes. If the exact search does find results but not the right book, click <strong>Not here? Show possible matches</strong>.</p>
<h2>Match all (review first)</h2>
<p>On the <strong>Library</strong> page, <strong>Match all</strong> looks up many books online and shows you what would change. <strong>Nothing is saved until you accept it.</strong></p>

Option | What it does
-- | --
Only books without a cover | Looks up only books that are missing a cover. Much faster for a large library.
Also tick changes to details already filled in | With this on, changes to existing details start ticked for every match. You still review every one.


<ul>
<li>If you already have an author with the suggested name, accepting <strong>merges</strong> the two: the books move to that author and the old entry is removed. These start ticked, because your own library confirms the name. <strong>A merge can't be undone.</strong></li>
<li>Brand-new names, and the "same person with a middle initial" suggestions, do <strong>not</strong> start ticked.</li>
<li><strong>Edit</strong> lets you type the name yourself, for entries Lectern can't work out.</li>
<li>Lectern doesn't guess when an entry isn't clearly one person (<code>Rob Grant &amp; Andrew Marshall</code>), and it leaves company names alone (<code>The DevOps Collective, Inc.</code>).</li>
</ul>
<p>Entries like <code>Frédéric Gros - foreword</code> or <code>David French - translator</code> usually come from the tags inside MP3 files. Tidying gives the plain name; running <strong>Match</strong> on the book fixes its real author.</p>
<h3>Find all photos (review first)</h3>
<p><strong>Find all photos</strong> looks up every author without a photo and shows what it found: the photo (<em>current → found</em>) and the bio, each with its own tick box.</p>
<ul>
<li><strong>High-confidence</strong> matches start ticked. Check the <strong>Found:</strong> name on each card: a similar name can be a different person.</li>
<li><strong>Accept</strong>, <strong>Skip</strong>, or <strong>Accept all ticked</strong>. Nothing is saved until you accept.</li>
<li><strong>Nothing new</strong> lists authors found online that have no photo there and the same bio as yours. <strong>Not found</strong> lists names the provider doesn't know; these are often folder names, so try <strong>Tidy names</strong> first.</li>
</ul>
<h2>Keeping your fixes</h2>
<p>Changes are saved on your Audiobookshelf server. To make sure a library scan never brings old details back:</p>
<ul>
<li>turn on <strong>Settings → Store metadata with item</strong> on the server;</li>
<li>in <strong>Libraries → (your library) → Scanner</strong>, keep <strong>Audiobookshelf metadata file</strong> at the top of the list.</li>
</ul></body></html>