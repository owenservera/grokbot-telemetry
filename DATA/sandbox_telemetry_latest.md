# sandbox_telemetry_parse — 2026-12-17 03:45:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4330145 lines=9419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4222 |
| `process_role_sample` | 4222 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4222} |
| `chromeGpuPssKb` | {'int': 4222} |
| `chromeOtherPssKb` | {'int': 4222} |
| `chromeProcesses` | {'int': 4222} |
| `chromeProfiles` | {'int': 4222} |
| `chromeRendererMaxPssKb` | {'int': 4222} |
| `chromeRendererPssKb` | {'int': 4222} |
| `chromeRenderers` | {'int': 4222} |
| `chromeTabs` | {'int': 4222} |
| `chromeTabsProbedProfiles` | {'int': 4222} |
| `chromeUtilityPssKb` | {'int': 4222} |
| `desktopPssKb` | {'int': 4222} |
| `hostPssKb` | {'int': 4222} |
| `kind` | {'str': 4222} |
| `memAvailableKb` | {'int': 4222} |
| `memTotalKb` | {'int': 4222} |
| `otherPssKb` | {'int': 4222} |
| `processes` | {'int': 4222} |
| `pssFallbackProcesses` | {'int': 4222} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4222} |
| `boundedLogPssKb` | {'int': 4222} |
| `boxNodeOtherPssKb` | {'int': 4222} |
| `cookiePersistPssKb` | {'int': 4222} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4222} |
| `execDaemonWindowProcesses` | {'int': 4222} |
| `execDaemonWindowPssKb` | {'int': 4222} |
| `kind` | {'str': 4222} |
| `playwrightServerPssKb` | {'int': 4222} |
| `playwrightWorkerPssKb` | {'int': 4222} |
| `sandHostPssKb` | {'int': 4222} |
| `sessionSyncPssKb` | {'int': 4222} |
| `supervisorPssKb` | {'int': 4222} |
| `uaGovernorPssKb` | {'int': 4222} |
| `unrecognizedNodeProcesses` | {'int': 4222} |
| `unrecognizedNodePssKb` | {'int': 4222} |
| `webBotAuthPssKb` | {'int': 4222} |
| `windowRouterPssKb` | {'int': 4222} |
| `xfcePanelPssKb` | {'int': 4222} |
| `xvfbPssKb` | {'int': 4222} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4222 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
