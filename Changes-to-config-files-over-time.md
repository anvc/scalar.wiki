Below is a list of changes to Scalar's config files and database scheme as development of the software progresses.  For example, a new feature might require a new field in one of the config files. When updating from GitHub to your local Scalar installation, you'll need to add these new fields to the config files or database tables.

## Update: 12 January 2015  
### Update to $config['rdf_fields'] array in system/application/config/rdf.php   
**Remove:**   
'part_of' => 'dcterms:isPartOf',   

## Update: 4 January 2015  
### Update to $config['namespaces'] array in system/application/config/rdf.php
**Add:**  
'prov' => 'http://www.w3.org/ns/prov#',

### Update to $config['rdf_fields'] array in system/application/config/rdf.php  
**Remove:**  
'name' => 'foaf:name',  
'user' => 'foaf:homepage',  
'fullname' => 'dcterms:creator',  
**Add:**  
'user' => array('foaf:homepage','prov:wasAttributedTo'),  
'fullname' => 'foaf:name',

## Update: 14 November 2014  
### Update to system/application/config/local_settings.php  
**Replace:**   
// Emails  
$config['email_replyto_address'] = '';   
$config['email_replyto_name'] = '';    
$config['email_send_live_books_to_admins'] = true;   
**With:**  
// Emails  
$config['email_replyto_address'] = '';   
$config['email_replyto_name'] = '';  
// SMTP (leave smtp_host field empty to use phpmailer instead). If using Gmail, you may need to enable access in security settings.  
$config['smtp_host'] = '';   
$config['smtp_auth'] = true;   
$config['smtp_username'] = '';      
$config['smtp_password'] = '';       
$config['smtp_secure'] = 'ssl';   // 'ssl' or 'tls'         
$config['smtp_port'] = 465;  

## Update: 13 November 2014  
### Added to $config['rdf_fields'] array in system/application/config/rdf.php   
'citation' => 'scalar:citation',  

## Update: 15 August 2014  
### Added to $config['rdf_fields'] array in system/application/config/rdf.php  
'paywall' => 'scalar:paywall',  
### Added to 'scalar_db_content'  
paywall  TINYINT(1) UNSIGNED DEFAULT 0  

## Update: 7 August 2014 
### Updated in $config['rdf_fields'] array in system/application/config/rdf.php  
Replace: 'is_live' => 'scalar:is_live',  
With: 'is_live' => 'scalar:isLive',  

## Update: 26 July 2014 
### Added to $config['rdf_fields'] array in system/application/config/rdf.php  
'is_live' => 'scalar:is_live',  

## Update: 15 May 2014  
### Added to system/application/config/local_settings.php
// chmod permissions when the system creates directories or places uploaded files (e.g., 0775)  
$config['chmod_mode'] = 0775;  

## Update: 17 February 2014 
### Added to system/application/config/local_settings.php  
// Default cover module   
$config['active_cover'] = 'cover';  
 
## Update: 26 December 2013  
### New database field, added to 'scalar_db_content'  
`recent_version_id` int(10) unsigned NOT NULL DEFAULT '0'   

## Update: 20 December 2013
### Added to $config['rdf_fields'] array of system/application/config/rdf.php   
'publisher' => 'dcterms:publisher',  
'publisher_thumbnail' => 'art:thumbnail',  
 
## Update: 9 December 2013  
### Added to system/application/language/en/content_land.php  
$lang['welcome.featured_books'] = 'Featured Books';  
$lang['welcome.other_books']    = 'Self-published Books';  

## Update: 3 December 2013  
### Added to system/application/config/local_settings.php  
// Default book index module (note that the index can be rerouted completely in /.htaccess)  
$config['active_book_list'] = 'book_list';  

## Update: 23 November 2013 
### Added to system/application/language/en/content_lang.php 
$lang['login.invalid'] 			= 'Invalid email or password';  
$lang['login.is_reset'] 		= 'The password for this account has been reset.  Please see your email for reset instructions or contact an administrator.'; 

## Update: 17 September 2013
### Added to system/application/config/rdf.php
// Internet Archive allowable filetypes when importing  
$config['internet_archive']['filetypes'] = array(  
			'MPEG4',  
			'512Kb+MPEG4',  
			'h.264',  
			'WAVE',  
			'QuickTime',  
			'160Kbps+MP3',  
			'128Kbps+MP3',  
			'64Kbps+MP3',  
			'56Kbps+MP3',  
			'VBR+MP3',  
			'JPEG+Thumb',  
			'JPEG',  
			'Text+PDF'  
); 
## Update: 4 September 2013 
### Added to $config['rdf_fields'] array of system/application/config/rdf.php  
'user' => 'foaf:homepage',  
### Changed in system/application/config/rdf.php   
Replace:  
$config['ontologies']['artstor'] = array(  
... with:  
$config['ontologies']['art'] = array( 
## Update: 18 July 2013
### Added to system/application/config/local_settings.php
// Default melon (Scalar skin), must have a corresponding folder in system/application/views/mellons/  
$config['active_melon'] = 'honeydew';
### Changed in system/application/config/template.php (replace the bottom with:)
// Blank wrapper for outputting XML, JSON, or single widgets, etc  
$template['blank']['template'] = 'arbors/blank/wrapper';  
$template['blank']['regions'] = array('content'); 
 
// External wrapper for loading external pages in an iframe  
$template['external']['template'] = 'arbors/external/wrapper';  
$template['blank']['regions'] = array('content'); 
 
// Admin wrapper including book index page, login, and dashboard area  
$template['admin']['template'] = 'arbors/admin/wrapper';  
$template['admin']['regions'] = array('cover', 'content'); 
 
// Scalar's first generation wrapper (2010-2012)  
$template['html']['template'] = 'arbors/html/wrapper';  
$template['html']['regions'] = array('content'); 
 
// Scalar's second generation wrapper (2012-)  
$template['html5_RDFa']['template'] = 'arbors/html5_RDFa/wrapper';  
$template['html5_RDFa']['regions'] = array('content'); 
### Added to system/application/language/en/content_lang.php
$lang['login.index']  		   = 'Index';  
$lang['login.guide']  		   = 'Guide'; 
 
$lang['page.no_content_author'] = 'Content hasn\'t yet been added to this page, click Edit below to add some.';  
$lang['page.no_content']        = 'Content hasn\'t yet been added to this page.'; 
### Changed to system/application/language/en/content_lang.php  
$lang['login.manage_content']  = 'Dashboard';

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