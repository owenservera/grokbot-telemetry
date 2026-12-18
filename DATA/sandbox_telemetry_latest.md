# sandbox_telemetry_parse — 2026-12-18 17:58:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6011665 lines=13047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5863 |
| `process_role_sample` | 5863 |
| `store_fuse_start` | 1311 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5863} |
| `chromeGpuPssKb` | {'int': 5863} |
| `chromeOtherPssKb` | {'int': 5863} |
| `chromeProcesses` | {'int': 5863} |
| `chromeProfiles` | {'int': 5863} |
| `chromeRendererMaxPssKb` | {'int': 5863} |
| `chromeRendererPssKb` | {'int': 5863} |
| `chromeRenderers` | {'int': 5863} |
| `chromeTabs` | {'int': 5863} |
| `chromeTabsProbedProfiles` | {'int': 5863} |
| `chromeUtilityPssKb` | {'int': 5863} |
| `desktopPssKb` | {'int': 5863} |
| `hostPssKb` | {'int': 5863} |
| `kind` | {'str': 5863} |
| `memAvailableKb` | {'int': 5863} |
| `memTotalKb` | {'int': 5863} |
| `otherPssKb` | {'int': 5863} |
| `processes` | {'int': 5863} |
| `pssFallbackProcesses` | {'int': 5863} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5863} |
| `boundedLogPssKb` | {'int': 5863} |
| `boxNodeOtherPssKb` | {'int': 5863} |
| `cookiePersistPssKb` | {'int': 5863} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5863} |
| `execDaemonWindowProcesses` | {'int': 5863} |
| `execDaemonWindowPssKb` | {'int': 5863} |
| `kind` | {'str': 5863} |
| `playwrightServerPssKb` | {'int': 5863} |
| `playwrightWorkerPssKb` | {'int': 5863} |
| `sandHostPssKb` | {'int': 5863} |
| `sessionSyncPssKb` | {'int': 5863} |
| `supervisorPssKb` | {'int': 5863} |
| `uaGovernorPssKb` | {'int': 5863} |
| `unrecognizedNodeProcesses` | {'int': 5863} |
| `unrecognizedNodePssKb` | {'int': 5863} |
| `webBotAuthPssKb` | {'int': 5863} |
| `windowRouterPssKb` | {'int': 5863} |
| `xfcePanelPssKb` | {'int': 5863} |
| `xvfbPssKb` | {'int': 5863} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1311} |
| `kind` | {'str': 1311} |
| `source` | {'str': 1311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5863 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
