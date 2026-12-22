# sandbox_telemetry_parse — 2026-12-22 05:43:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7290806 lines=15808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7115 |
| `process_role_sample` | 7115 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7115} |
| `chromeGpuPssKb` | {'int': 7115} |
| `chromeOtherPssKb` | {'int': 7115} |
| `chromeProcesses` | {'int': 7115} |
| `chromeProfiles` | {'int': 7115} |
| `chromeRendererMaxPssKb` | {'int': 7115} |
| `chromeRendererPssKb` | {'int': 7115} |
| `chromeRenderers` | {'int': 7115} |
| `chromeTabs` | {'int': 7115} |
| `chromeTabsProbedProfiles` | {'int': 7115} |
| `chromeUtilityPssKb` | {'int': 7115} |
| `desktopPssKb` | {'int': 7115} |
| `hostPssKb` | {'int': 7115} |
| `kind` | {'str': 7115} |
| `memAvailableKb` | {'int': 7115} |
| `memTotalKb` | {'int': 7115} |
| `otherPssKb` | {'int': 7115} |
| `processes` | {'int': 7115} |
| `pssFallbackProcesses` | {'int': 7115} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7115} |
| `boundedLogPssKb` | {'int': 7115} |
| `boxNodeOtherPssKb` | {'int': 7115} |
| `cookiePersistPssKb` | {'int': 7115} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7115} |
| `execDaemonWindowProcesses` | {'int': 7115} |
| `execDaemonWindowPssKb` | {'int': 7115} |
| `kind` | {'str': 7115} |
| `playwrightServerPssKb` | {'int': 7115} |
| `playwrightWorkerPssKb` | {'int': 7115} |
| `sandHostPssKb` | {'int': 7115} |
| `sessionSyncPssKb` | {'int': 7115} |
| `supervisorPssKb` | {'int': 7115} |
| `uaGovernorPssKb` | {'int': 7115} |
| `unrecognizedNodeProcesses` | {'int': 7115} |
| `unrecognizedNodePssKb` | {'int': 7115} |
| `webBotAuthPssKb` | {'int': 7115} |
| `windowRouterPssKb` | {'int': 7115} |
| `xfcePanelPssKb` | {'int': 7115} |
| `xvfbPssKb` | {'int': 7115} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7115 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
