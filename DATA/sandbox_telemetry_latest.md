# sandbox_telemetry_parse — 2026-12-22 23:01:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7972669 lines=17301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7777 |
| `process_role_sample` | 7777 |
| `store_fuse_start` | 1735 |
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
| `chromeBrowserPssKb` | {'int': 7777} |
| `chromeGpuPssKb` | {'int': 7777} |
| `chromeOtherPssKb` | {'int': 7777} |
| `chromeProcesses` | {'int': 7777} |
| `chromeProfiles` | {'int': 7777} |
| `chromeRendererMaxPssKb` | {'int': 7777} |
| `chromeRendererPssKb` | {'int': 7777} |
| `chromeRenderers` | {'int': 7777} |
| `chromeTabs` | {'int': 7777} |
| `chromeTabsProbedProfiles` | {'int': 7777} |
| `chromeUtilityPssKb` | {'int': 7777} |
| `desktopPssKb` | {'int': 7777} |
| `hostPssKb` | {'int': 7777} |
| `kind` | {'str': 7777} |
| `memAvailableKb` | {'int': 7777} |
| `memTotalKb` | {'int': 7777} |
| `otherPssKb` | {'int': 7777} |
| `processes` | {'int': 7777} |
| `pssFallbackProcesses` | {'int': 7777} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7777} |
| `boundedLogPssKb` | {'int': 7777} |
| `boxNodeOtherPssKb` | {'int': 7777} |
| `cookiePersistPssKb` | {'int': 7777} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7777} |
| `execDaemonWindowProcesses` | {'int': 7777} |
| `execDaemonWindowPssKb` | {'int': 7777} |
| `kind` | {'str': 7777} |
| `playwrightServerPssKb` | {'int': 7777} |
| `playwrightWorkerPssKb` | {'int': 7777} |
| `sandHostPssKb` | {'int': 7777} |
| `sessionSyncPssKb` | {'int': 7777} |
| `supervisorPssKb` | {'int': 7777} |
| `uaGovernorPssKb` | {'int': 7777} |
| `unrecognizedNodeProcesses` | {'int': 7777} |
| `unrecognizedNodePssKb` | {'int': 7777} |
| `webBotAuthPssKb` | {'int': 7777} |
| `windowRouterPssKb` | {'int': 7777} |
| `xfcePanelPssKb` | {'int': 7777} |
| `xvfbPssKb` | {'int': 7777} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1735} |
| `kind` | {'str': 1735} |
| `source` | {'str': 1735} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7777 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
