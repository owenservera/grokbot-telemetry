# sandbox_telemetry_parse — 2026-12-19 02:54:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6401753 lines=13888
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6245 |
| `process_role_sample` | 6245 |
| `store_fuse_start` | 1388 |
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
| `chromeBrowserPssKb` | {'int': 6245} |
| `chromeGpuPssKb` | {'int': 6245} |
| `chromeOtherPssKb` | {'int': 6245} |
| `chromeProcesses` | {'int': 6245} |
| `chromeProfiles` | {'int': 6245} |
| `chromeRendererMaxPssKb` | {'int': 6245} |
| `chromeRendererPssKb` | {'int': 6245} |
| `chromeRenderers` | {'int': 6245} |
| `chromeTabs` | {'int': 6245} |
| `chromeTabsProbedProfiles` | {'int': 6245} |
| `chromeUtilityPssKb` | {'int': 6245} |
| `desktopPssKb` | {'int': 6245} |
| `hostPssKb` | {'int': 6245} |
| `kind` | {'str': 6245} |
| `memAvailableKb` | {'int': 6245} |
| `memTotalKb` | {'int': 6245} |
| `otherPssKb` | {'int': 6245} |
| `processes` | {'int': 6245} |
| `pssFallbackProcesses` | {'int': 6245} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6245} |
| `boundedLogPssKb` | {'int': 6245} |
| `boxNodeOtherPssKb` | {'int': 6245} |
| `cookiePersistPssKb` | {'int': 6245} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6245} |
| `execDaemonWindowProcesses` | {'int': 6245} |
| `execDaemonWindowPssKb` | {'int': 6245} |
| `kind` | {'str': 6245} |
| `playwrightServerPssKb` | {'int': 6245} |
| `playwrightWorkerPssKb` | {'int': 6245} |
| `sandHostPssKb` | {'int': 6245} |
| `sessionSyncPssKb` | {'int': 6245} |
| `supervisorPssKb` | {'int': 6245} |
| `uaGovernorPssKb` | {'int': 6245} |
| `unrecognizedNodeProcesses` | {'int': 6245} |
| `unrecognizedNodePssKb` | {'int': 6245} |
| `webBotAuthPssKb` | {'int': 6245} |
| `windowRouterPssKb` | {'int': 6245} |
| `xfcePanelPssKb` | {'int': 6245} |
| `xvfbPssKb` | {'int': 6245} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1388} |
| `kind` | {'str': 1388} |
| `source` | {'str': 1388} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6245 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
