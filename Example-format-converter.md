	<?php
	function wkt_to_json($wkt) {
	  $geom = geoPHP::load($wkt,'wkt');
	  return $geom->out('json');
	}
	
	function wkt_to_kml($wkt) {
	  $geom = geoPHP::load($wkt,'wkt');
	  return $geom->out('kml');
	}
	
	function wkt_to_address($wkt) {
	  $geom = geoPHP::load($wkt,'wkt');
	  return $geom->out('google_geocode');
	}
	
	function wkt_to_gpx($wkt) {
	  $geom = geoPHP::load($wkt,'wkt');
	  return $geom->out('gpx');
	}
	
	function json_to_wkt($json) {
	  $geom = geoPHP::load($json,'json');
	  return $geom->out('wkt');
	}
	
	function json_to_kml($json) {
	  $geom = geoPHP::load($json,'json');
	  return $geom->out('kml');
	}
	
	function json_to_address($json) {
	  $geom = geoPHP::load($json,'json');
	  return $geom->out('google_geocode');
	}
	
	function json_to_gpx($json) {
	  $geom = geoPHP::load($json,'json');
	  return $geom->out('gpx');
	}
	
	function kml_to_wkt($kml) {
	  $geom = geoPHP::load($kml,'kml');
	  return $geom->out('wkt');
	}
	
	function kml_to_json($kml) {
	  $geom = geoPHP::load($kml,'kml');
	  return $geom->out('json');
	}
	
	function kml_to_address($kml) {
	  $geom = geoPHP::load($kml,'kml');
	  return $geom->out('google_geocode');
	}
	
	function kml_to_gpx($kml) {
	  $geom = geoPHP::load($kml,'kml');
	  return $geom->out('gpx');
	}
	
	function gpx_to_wkt($gpx) {
	  $geom = geoPHP::load($gpx,'gpx');
	  return $geom->out('wkt');
	}
	
	function gpx_to_json($gpx) {
	  $geom = geoPHP::load($gpx,'gpx');
	  return $geom->out('json');
	}
	
	function gpx_to_kml($gpx) {
	  $geom = geoPHP::load($gpx,'gpx');
	  return $geom->out('kml');
	}
	
	function gpx_to_address($gpx) {
	  $geom = geoPHP::load($gpx,'gpx');
	  return $geom->out('google_geocode');
	}
	
	function address_to_wkt($address) {
	$geom = geoPHP::load($address,'google_geocode');
	  return $geom->out('wkt');
	}
	
	function address_to_json($address) {
	  $geom = geoPHP::load($address,'google_geocode');
	  return $geom->out('json');
	}
	
	function address_to_kml($address) {
	  $geom = geoPHP::load($address,'google_geocode');
	  return $geom->out('kml');
	}
	
	function address_to_gpx($address) {
	  $geom = geoPHP::load($address,'google_geocode');
	  return $geom->out('gpx');
	}