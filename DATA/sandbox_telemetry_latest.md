# sandbox_telemetry_parse — 2026-12-23 04:53:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8222149 lines=17837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8020 |
| `process_role_sample` | 8020 |
| `store_fuse_start` | 1785 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8020} |
| `chromeGpuPssKb` | {'int': 8020} |
| `chromeOtherPssKb` | {'int': 8020} |
| `chromeProcesses` | {'int': 8020} |
| `chromeProfiles` | {'int': 8020} |
| `chromeRendererMaxPssKb` | {'int': 8020} |
| `chromeRendererPssKb` | {'int': 8020} |
| `chromeRenderers` | {'int': 8020} |
| `chromeTabs` | {'int': 8020} |
| `chromeTabsProbedProfiles` | {'int': 8020} |
| `chromeUtilityPssKb` | {'int': 8020} |
| `desktopPssKb` | {'int': 8020} |
| `hostPssKb` | {'int': 8020} |
| `kind` | {'str': 8020} |
| `memAvailableKb` | {'int': 8020} |
| `memTotalKb` | {'int': 8020} |
| `otherPssKb` | {'int': 8020} |
| `processes` | {'int': 8020} |
| `pssFallbackProcesses` | {'int': 8020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8020} |
| `boundedLogPssKb` | {'int': 8020} |
| `boxNodeOtherPssKb` | {'int': 8020} |
| `cookiePersistPssKb` | {'int': 8020} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8020} |
| `execDaemonWindowProcesses` | {'int': 8020} |
| `execDaemonWindowPssKb` | {'int': 8020} |
| `kind` | {'str': 8020} |
| `playwrightServerPssKb` | {'int': 8020} |
| `playwrightWorkerPssKb` | {'int': 8020} |
| `sandHostPssKb` | {'int': 8020} |
| `sessionSyncPssKb` | {'int': 8020} |
| `supervisorPssKb` | {'int': 8020} |
| `uaGovernorPssKb` | {'int': 8020} |
| `unrecognizedNodeProcesses` | {'int': 8020} |
| `unrecognizedNodePssKb` | {'int': 8020} |
| `webBotAuthPssKb` | {'int': 8020} |
| `windowRouterPssKb` | {'int': 8020} |
| `xfcePanelPssKb` | {'int': 8020} |
| `xvfbPssKb` | {'int': 8020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1785} |
| `kind` | {'str': 1785} |
| `source` | {'str': 1785} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
