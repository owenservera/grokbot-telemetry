# sandbox_telemetry_parse — 2026-12-18 17:36:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5997287 lines=13015
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5849 |
| `process_role_sample` | 5849 |
| `store_fuse_start` | 1307 |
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
| `chromeBrowserPssKb` | {'int': 5849} |
| `chromeGpuPssKb` | {'int': 5849} |
| `chromeOtherPssKb` | {'int': 5849} |
| `chromeProcesses` | {'int': 5849} |
| `chromeProfiles` | {'int': 5849} |
| `chromeRendererMaxPssKb` | {'int': 5849} |
| `chromeRendererPssKb` | {'int': 5849} |
| `chromeRenderers` | {'int': 5849} |
| `chromeTabs` | {'int': 5849} |
| `chromeTabsProbedProfiles` | {'int': 5849} |
| `chromeUtilityPssKb` | {'int': 5849} |
| `desktopPssKb` | {'int': 5849} |
| `hostPssKb` | {'int': 5849} |
| `kind` | {'str': 5849} |
| `memAvailableKb` | {'int': 5849} |
| `memTotalKb` | {'int': 5849} |
| `otherPssKb` | {'int': 5849} |
| `processes` | {'int': 5849} |
| `pssFallbackProcesses` | {'int': 5849} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5849} |
| `boundedLogPssKb` | {'int': 5849} |
| `boxNodeOtherPssKb` | {'int': 5849} |
| `cookiePersistPssKb` | {'int': 5849} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5849} |
| `execDaemonWindowProcesses` | {'int': 5849} |
| `execDaemonWindowPssKb` | {'int': 5849} |
| `kind` | {'str': 5849} |
| `playwrightServerPssKb` | {'int': 5849} |
| `playwrightWorkerPssKb` | {'int': 5849} |
| `sandHostPssKb` | {'int': 5849} |
| `sessionSyncPssKb` | {'int': 5849} |
| `supervisorPssKb` | {'int': 5849} |
| `uaGovernorPssKb` | {'int': 5849} |
| `unrecognizedNodeProcesses` | {'int': 5849} |
| `unrecognizedNodePssKb` | {'int': 5849} |
| `webBotAuthPssKb` | {'int': 5849} |
| `windowRouterPssKb` | {'int': 5849} |
| `xfcePanelPssKb` | {'int': 5849} |
| `xvfbPssKb` | {'int': 5849} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1307} |
| `kind` | {'str': 1307} |
| `source` | {'str': 1307} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5849 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
