# sandbox_telemetry_parse — 2026-12-16 10:10:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3528511 lines=7711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3440 |
| `process_role_sample` | 3440 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3440} |
| `chromeGpuPssKb` | {'int': 3440} |
| `chromeOtherPssKb` | {'int': 3440} |
| `chromeProcesses` | {'int': 3440} |
| `chromeProfiles` | {'int': 3440} |
| `chromeRendererMaxPssKb` | {'int': 3440} |
| `chromeRendererPssKb` | {'int': 3440} |
| `chromeRenderers` | {'int': 3440} |
| `chromeTabs` | {'int': 3440} |
| `chromeTabsProbedProfiles` | {'int': 3440} |
| `chromeUtilityPssKb` | {'int': 3440} |
| `desktopPssKb` | {'int': 3440} |
| `hostPssKb` | {'int': 3440} |
| `kind` | {'str': 3440} |
| `memAvailableKb` | {'int': 3440} |
| `memTotalKb` | {'int': 3440} |
| `otherPssKb` | {'int': 3440} |
| `processes` | {'int': 3440} |
| `pssFallbackProcesses` | {'int': 3440} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3440} |
| `boundedLogPssKb` | {'int': 3440} |
| `boxNodeOtherPssKb` | {'int': 3440} |
| `cookiePersistPssKb` | {'int': 3440} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3440} |
| `execDaemonWindowProcesses` | {'int': 3440} |
| `execDaemonWindowPssKb` | {'int': 3440} |
| `kind` | {'str': 3440} |
| `playwrightServerPssKb` | {'int': 3440} |
| `playwrightWorkerPssKb` | {'int': 3440} |
| `sandHostPssKb` | {'int': 3440} |
| `sessionSyncPssKb` | {'int': 3440} |
| `supervisorPssKb` | {'int': 3440} |
| `uaGovernorPssKb` | {'int': 3440} |
| `unrecognizedNodeProcesses` | {'int': 3440} |
| `unrecognizedNodePssKb` | {'int': 3440} |
| `webBotAuthPssKb` | {'int': 3440} |
| `windowRouterPssKb` | {'int': 3440} |
| `xfcePanelPssKb` | {'int': 3440} |
| `xvfbPssKb` | {'int': 3440} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3440 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
