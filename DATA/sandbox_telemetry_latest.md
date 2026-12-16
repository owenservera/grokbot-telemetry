# sandbox_telemetry_parse — 2026-12-16 06:22:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3356507 lines=7347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3272 |
| `process_role_sample` | 3272 |
| `store_fuse_start` | 793 |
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
| `chromeBrowserPssKb` | {'int': 3272} |
| `chromeGpuPssKb` | {'int': 3272} |
| `chromeOtherPssKb` | {'int': 3272} |
| `chromeProcesses` | {'int': 3272} |
| `chromeProfiles` | {'int': 3272} |
| `chromeRendererMaxPssKb` | {'int': 3272} |
| `chromeRendererPssKb` | {'int': 3272} |
| `chromeRenderers` | {'int': 3272} |
| `chromeTabs` | {'int': 3272} |
| `chromeTabsProbedProfiles` | {'int': 3272} |
| `chromeUtilityPssKb` | {'int': 3272} |
| `desktopPssKb` | {'int': 3272} |
| `hostPssKb` | {'int': 3272} |
| `kind` | {'str': 3272} |
| `memAvailableKb` | {'int': 3272} |
| `memTotalKb` | {'int': 3272} |
| `otherPssKb` | {'int': 3272} |
| `processes` | {'int': 3272} |
| `pssFallbackProcesses` | {'int': 3272} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3272} |
| `boundedLogPssKb` | {'int': 3272} |
| `boxNodeOtherPssKb` | {'int': 3272} |
| `cookiePersistPssKb` | {'int': 3272} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3272} |
| `execDaemonWindowProcesses` | {'int': 3272} |
| `execDaemonWindowPssKb` | {'int': 3272} |
| `kind` | {'str': 3272} |
| `playwrightServerPssKb` | {'int': 3272} |
| `playwrightWorkerPssKb` | {'int': 3272} |
| `sandHostPssKb` | {'int': 3272} |
| `sessionSyncPssKb` | {'int': 3272} |
| `supervisorPssKb` | {'int': 3272} |
| `uaGovernorPssKb` | {'int': 3272} |
| `unrecognizedNodeProcesses` | {'int': 3272} |
| `unrecognizedNodePssKb` | {'int': 3272} |
| `webBotAuthPssKb` | {'int': 3272} |
| `windowRouterPssKb` | {'int': 3272} |
| `xfcePanelPssKb` | {'int': 3272} |
| `xvfbPssKb` | {'int': 3272} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3272 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
