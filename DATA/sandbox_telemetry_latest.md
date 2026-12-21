# sandbox_telemetry_parse — 2026-12-21 19:34:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6843777 lines=14845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6677 |
| `process_role_sample` | 6677 |
| `store_fuse_start` | 1479 |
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
| `chromeBrowserPssKb` | {'int': 6677} |
| `chromeGpuPssKb` | {'int': 6677} |
| `chromeOtherPssKb` | {'int': 6677} |
| `chromeProcesses` | {'int': 6677} |
| `chromeProfiles` | {'int': 6677} |
| `chromeRendererMaxPssKb` | {'int': 6677} |
| `chromeRendererPssKb` | {'int': 6677} |
| `chromeRenderers` | {'int': 6677} |
| `chromeTabs` | {'int': 6677} |
| `chromeTabsProbedProfiles` | {'int': 6677} |
| `chromeUtilityPssKb` | {'int': 6677} |
| `desktopPssKb` | {'int': 6677} |
| `hostPssKb` | {'int': 6677} |
| `kind` | {'str': 6677} |
| `memAvailableKb` | {'int': 6677} |
| `memTotalKb` | {'int': 6677} |
| `otherPssKb` | {'int': 6677} |
| `processes` | {'int': 6677} |
| `pssFallbackProcesses` | {'int': 6677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6677} |
| `boundedLogPssKb` | {'int': 6677} |
| `boxNodeOtherPssKb` | {'int': 6677} |
| `cookiePersistPssKb` | {'int': 6677} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6677} |
| `execDaemonWindowProcesses` | {'int': 6677} |
| `execDaemonWindowPssKb` | {'int': 6677} |
| `kind` | {'str': 6677} |
| `playwrightServerPssKb` | {'int': 6677} |
| `playwrightWorkerPssKb` | {'int': 6677} |
| `sandHostPssKb` | {'int': 6677} |
| `sessionSyncPssKb` | {'int': 6677} |
| `supervisorPssKb` | {'int': 6677} |
| `uaGovernorPssKb` | {'int': 6677} |
| `unrecognizedNodeProcesses` | {'int': 6677} |
| `unrecognizedNodePssKb` | {'int': 6677} |
| `webBotAuthPssKb` | {'int': 6677} |
| `windowRouterPssKb` | {'int': 6677} |
| `xfcePanelPssKb` | {'int': 6677} |
| `xvfbPssKb` | {'int': 6677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1479} |
| `kind` | {'str': 1479} |
| `source` | {'str': 1479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
