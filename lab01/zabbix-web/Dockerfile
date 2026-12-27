FROM zabbix/zabbix-web-nginx-pgsql:ubuntu-6.4-latest

USER root
RUN <<'SH'
set -eu
php <<'PHP'
<?php
$entrypoint = '/usr/share/zabbix/api_jsonrpc.php';
$source = file_get_contents($entrypoint);
$anchor = '$data = $http_request->body();';
$replacement = <<<'COMPAT'
$data = $http_request->body();

// Grafana Zabbix 4.6.1 sends null parameters for this parameterless method.
$request = json_decode($data);
if (is_object($request) && ($request->method ?? null) === 'apiinfo.version'
		&& property_exists($request, 'params') && $request->params === null) {
	$request->params = [];
	$data = json_encode($request, JSON_THROW_ON_ERROR);
}
COMPAT;

$patched = str_replace($anchor, $replacement, $source, $matches);
if ($matches !== 1 || file_put_contents($entrypoint, $patched) === false) {
	throw new RuntimeException('Could not patch the Zabbix API entry point.');
}
PHP
php -l /usr/share/zabbix/api_jsonrpc.php
SH
USER 1997
