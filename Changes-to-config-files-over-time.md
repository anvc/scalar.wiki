Below is a list of changes to Scalar's config files (kept in system/application/config) as development of the software progresses.  For example, a new feature might require a new field in one of the config files. When updating from GitHub to your local Scalar installation, you'll need to add these new fields to the config files.

## Update: 8 July 2013
### Changed in system/application/config/local_settings.php (replaced Soundcloud key with client id)
// Soundcloud client id  
$config['soundcloud_id'] = '';

## Update: 6 July 2013
### Added to system/application/config/local_settings.php
// Digital Public Library of America key  
$config['dpla_key'] = '';

// Flowplayer key  
$config['flowplayer_key'] = '';

// Google Maps key  
$config['google_maps_key'] = '';

// Custom message displayed inside a book. Will remain hidden after user closes the popup for the first time.  
$config['book_msg'] = '';  
$config['book_msg_cookie_name'] = 'ci_hide_scalar_book_msg';

// If true, keep self-published books on the book index page hidden under a tab  
$config['index_hide_published'] = true;
### Added to the bottom of system/application/config/routes.php
$route['^rdf$'] = "rdf/index";  // rdf/ (system)
### Added to $config['rdf_fields'] array of system/application/config/rdf.php
'has_part' => 'dcterms:hasPart',