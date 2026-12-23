# sandbox_telemetry_parse — 2026-12-23 05:48:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8265000 lines=17926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8062 |
| `process_role_sample` | 8062 |
| `store_fuse_start` | 1790 |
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
| `chromeBrowserPssKb` | {'int': 8062} |
| `chromeGpuPssKb` | {'int': 8062} |
| `chromeOtherPssKb` | {'int': 8062} |
| `chromeProcesses` | {'int': 8062} |
| `chromeProfiles` | {'int': 8062} |
| `chromeRendererMaxPssKb` | {'int': 8062} |
| `chromeRendererPssKb` | {'int': 8062} |
| `chromeRenderers` | {'int': 8062} |
| `chromeTabs` | {'int': 8062} |
| `chromeTabsProbedProfiles` | {'int': 8062} |
| `chromeUtilityPssKb` | {'int': 8062} |
| `desktopPssKb` | {'int': 8062} |
| `hostPssKb` | {'int': 8062} |
| `kind` | {'str': 8062} |
| `memAvailableKb` | {'int': 8062} |
| `memTotalKb` | {'int': 8062} |
| `otherPssKb` | {'int': 8062} |
| `processes` | {'int': 8062} |
| `pssFallbackProcesses` | {'int': 8062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8062} |
| `boundedLogPssKb` | {'int': 8062} |
| `boxNodeOtherPssKb` | {'int': 8062} |
| `cookiePersistPssKb` | {'int': 8062} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8062} |
| `execDaemonWindowProcesses` | {'int': 8062} |
| `execDaemonWindowPssKb` | {'int': 8062} |
| `kind` | {'str': 8062} |
| `playwrightServerPssKb` | {'int': 8062} |
| `playwrightWorkerPssKb` | {'int': 8062} |
| `sandHostPssKb` | {'int': 8062} |
| `sessionSyncPssKb` | {'int': 8062} |
| `supervisorPssKb` | {'int': 8062} |
| `uaGovernorPssKb` | {'int': 8062} |
| `unrecognizedNodeProcesses` | {'int': 8062} |
| `unrecognizedNodePssKb` | {'int': 8062} |
| `webBotAuthPssKb` | {'int': 8062} |
| `windowRouterPssKb` | {'int': 8062} |
| `xfcePanelPssKb` | {'int': 8062} |
| `xvfbPssKb` | {'int': 8062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1790} |
| `kind` | {'str': 1790} |
| `source` | {'str': 1790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
