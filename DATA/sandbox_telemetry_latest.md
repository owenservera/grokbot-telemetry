# sandbox_telemetry_parse — 2026-12-16 22:27:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4083056 lines=8892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3981 |
| `process_role_sample` | 3981 |
| `store_fuse_start` | 920 |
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
| `chromeBrowserPssKb` | {'int': 3981} |
| `chromeGpuPssKb` | {'int': 3981} |
| `chromeOtherPssKb` | {'int': 3981} |
| `chromeProcesses` | {'int': 3981} |
| `chromeProfiles` | {'int': 3981} |
| `chromeRendererMaxPssKb` | {'int': 3981} |
| `chromeRendererPssKb` | {'int': 3981} |
| `chromeRenderers` | {'int': 3981} |
| `chromeTabs` | {'int': 3981} |
| `chromeTabsProbedProfiles` | {'int': 3981} |
| `chromeUtilityPssKb` | {'int': 3981} |
| `desktopPssKb` | {'int': 3981} |
| `hostPssKb` | {'int': 3981} |
| `kind` | {'str': 3981} |
| `memAvailableKb` | {'int': 3981} |
| `memTotalKb` | {'int': 3981} |
| `otherPssKb` | {'int': 3981} |
| `processes` | {'int': 3981} |
| `pssFallbackProcesses` | {'int': 3981} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3981} |
| `boundedLogPssKb` | {'int': 3981} |
| `boxNodeOtherPssKb` | {'int': 3981} |
| `cookiePersistPssKb` | {'int': 3981} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3981} |
| `execDaemonWindowProcesses` | {'int': 3981} |
| `execDaemonWindowPssKb` | {'int': 3981} |
| `kind` | {'str': 3981} |
| `playwrightServerPssKb` | {'int': 3981} |
| `playwrightWorkerPssKb` | {'int': 3981} |
| `sandHostPssKb` | {'int': 3981} |
| `sessionSyncPssKb` | {'int': 3981} |
| `supervisorPssKb` | {'int': 3981} |
| `uaGovernorPssKb` | {'int': 3981} |
| `unrecognizedNodeProcesses` | {'int': 3981} |
| `unrecognizedNodePssKb` | {'int': 3981} |
| `webBotAuthPssKb` | {'int': 3981} |
| `windowRouterPssKb` | {'int': 3981} |
| `xfcePanelPssKb` | {'int': 3981} |
| `xvfbPssKb` | {'int': 3981} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 920} |
| `kind` | {'str': 920} |
| `source` | {'str': 920} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3981 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
