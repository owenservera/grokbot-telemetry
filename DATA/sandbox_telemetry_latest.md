# sandbox_telemetry_parse — 2026-12-22 07:57:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7377326 lines=16000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7199 |
| `process_role_sample` | 7199 |
| `store_fuse_start` | 1590 |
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
| `chromeBrowserPssKb` | {'int': 7199} |
| `chromeGpuPssKb` | {'int': 7199} |
| `chromeOtherPssKb` | {'int': 7199} |
| `chromeProcesses` | {'int': 7199} |
| `chromeProfiles` | {'int': 7199} |
| `chromeRendererMaxPssKb` | {'int': 7199} |
| `chromeRendererPssKb` | {'int': 7199} |
| `chromeRenderers` | {'int': 7199} |
| `chromeTabs` | {'int': 7199} |
| `chromeTabsProbedProfiles` | {'int': 7199} |
| `chromeUtilityPssKb` | {'int': 7199} |
| `desktopPssKb` | {'int': 7199} |
| `hostPssKb` | {'int': 7199} |
| `kind` | {'str': 7199} |
| `memAvailableKb` | {'int': 7199} |
| `memTotalKb` | {'int': 7199} |
| `otherPssKb` | {'int': 7199} |
| `processes` | {'int': 7199} |
| `pssFallbackProcesses` | {'int': 7199} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7199} |
| `boundedLogPssKb` | {'int': 7199} |
| `boxNodeOtherPssKb` | {'int': 7199} |
| `cookiePersistPssKb` | {'int': 7199} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7199} |
| `execDaemonWindowProcesses` | {'int': 7199} |
| `execDaemonWindowPssKb` | {'int': 7199} |
| `kind` | {'str': 7199} |
| `playwrightServerPssKb` | {'int': 7199} |
| `playwrightWorkerPssKb` | {'int': 7199} |
| `sandHostPssKb` | {'int': 7199} |
| `sessionSyncPssKb` | {'int': 7199} |
| `supervisorPssKb` | {'int': 7199} |
| `uaGovernorPssKb` | {'int': 7199} |
| `unrecognizedNodeProcesses` | {'int': 7199} |
| `unrecognizedNodePssKb` | {'int': 7199} |
| `webBotAuthPssKb` | {'int': 7199} |
| `windowRouterPssKb` | {'int': 7199} |
| `xfcePanelPssKb` | {'int': 7199} |
| `xvfbPssKb` | {'int': 7199} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1590} |
| `kind` | {'str': 1590} |
| `source` | {'str': 1590} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7199 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
