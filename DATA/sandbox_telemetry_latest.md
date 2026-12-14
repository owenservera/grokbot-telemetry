# sandbox_telemetry_parse — 2026-12-14 20:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1892927 lines=4174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1848 |
| `process_role_sample` | 1848 |
| `store_fuse_start` | 470 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1848} |
| `chromeGpuPssKb` | {'int': 1848} |
| `chromeOtherPssKb` | {'int': 1848} |
| `chromeProcesses` | {'int': 1848} |
| `chromeProfiles` | {'int': 1848} |
| `chromeRendererMaxPssKb` | {'int': 1848} |
| `chromeRendererPssKb` | {'int': 1848} |
| `chromeRenderers` | {'int': 1848} |
| `chromeTabs` | {'int': 1848} |
| `chromeTabsProbedProfiles` | {'int': 1848} |
| `chromeUtilityPssKb` | {'int': 1848} |
| `desktopPssKb` | {'int': 1848} |
| `hostPssKb` | {'int': 1848} |
| `kind` | {'str': 1848} |
| `memAvailableKb` | {'int': 1848} |
| `memTotalKb` | {'int': 1848} |
| `otherPssKb` | {'int': 1848} |
| `processes` | {'int': 1848} |
| `pssFallbackProcesses` | {'int': 1848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1848} |
| `boundedLogPssKb` | {'int': 1848} |
| `boxNodeOtherPssKb` | {'int': 1848} |
| `cookiePersistPssKb` | {'int': 1848} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1848} |
| `execDaemonWindowProcesses` | {'int': 1848} |
| `execDaemonWindowPssKb` | {'int': 1848} |
| `kind` | {'str': 1848} |
| `playwrightServerPssKb` | {'int': 1848} |
| `playwrightWorkerPssKb` | {'int': 1848} |
| `sandHostPssKb` | {'int': 1848} |
| `sessionSyncPssKb` | {'int': 1848} |
| `supervisorPssKb` | {'int': 1848} |
| `uaGovernorPssKb` | {'int': 1848} |
| `unrecognizedNodeProcesses` | {'int': 1848} |
| `unrecognizedNodePssKb` | {'int': 1848} |
| `webBotAuthPssKb` | {'int': 1848} |
| `windowRouterPssKb` | {'int': 1848} |
| `xfcePanelPssKb` | {'int': 1848} |
| `xvfbPssKb` | {'int': 1848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 470} |
| `kind` | {'str': 470} |
| `source` | {'str': 470} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
