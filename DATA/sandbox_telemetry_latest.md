# sandbox_telemetry_parse — 2026-12-23 03:00:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8139395 lines=17664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7939 |
| `process_role_sample` | 7939 |
| `store_fuse_start` | 1774 |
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
| `chromeBrowserPssKb` | {'int': 7939} |
| `chromeGpuPssKb` | {'int': 7939} |
| `chromeOtherPssKb` | {'int': 7939} |
| `chromeProcesses` | {'int': 7939} |
| `chromeProfiles` | {'int': 7939} |
| `chromeRendererMaxPssKb` | {'int': 7939} |
| `chromeRendererPssKb` | {'int': 7939} |
| `chromeRenderers` | {'int': 7939} |
| `chromeTabs` | {'int': 7939} |
| `chromeTabsProbedProfiles` | {'int': 7939} |
| `chromeUtilityPssKb` | {'int': 7939} |
| `desktopPssKb` | {'int': 7939} |
| `hostPssKb` | {'int': 7939} |
| `kind` | {'str': 7939} |
| `memAvailableKb` | {'int': 7939} |
| `memTotalKb` | {'int': 7939} |
| `otherPssKb` | {'int': 7939} |
| `processes` | {'int': 7939} |
| `pssFallbackProcesses` | {'int': 7939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7939} |
| `boundedLogPssKb` | {'int': 7939} |
| `boxNodeOtherPssKb` | {'int': 7939} |
| `cookiePersistPssKb` | {'int': 7939} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7939} |
| `execDaemonWindowProcesses` | {'int': 7939} |
| `execDaemonWindowPssKb` | {'int': 7939} |
| `kind` | {'str': 7939} |
| `playwrightServerPssKb` | {'int': 7939} |
| `playwrightWorkerPssKb` | {'int': 7939} |
| `sandHostPssKb` | {'int': 7939} |
| `sessionSyncPssKb` | {'int': 7939} |
| `supervisorPssKb` | {'int': 7939} |
| `uaGovernorPssKb` | {'int': 7939} |
| `unrecognizedNodeProcesses` | {'int': 7939} |
| `unrecognizedNodePssKb` | {'int': 7939} |
| `webBotAuthPssKb` | {'int': 7939} |
| `windowRouterPssKb` | {'int': 7939} |
| `xfcePanelPssKb` | {'int': 7939} |
| `xvfbPssKb` | {'int': 7939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1774} |
| `kind` | {'str': 1774} |
| `source` | {'str': 1774} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
