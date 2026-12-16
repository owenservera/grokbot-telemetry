# sandbox_telemetry_parse — 2026-12-17 00:42:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4192537 lines=9123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4088 |
| `process_role_sample` | 4088 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4088} |
| `chromeGpuPssKb` | {'int': 4088} |
| `chromeOtherPssKb` | {'int': 4088} |
| `chromeProcesses` | {'int': 4088} |
| `chromeProfiles` | {'int': 4088} |
| `chromeRendererMaxPssKb` | {'int': 4088} |
| `chromeRendererPssKb` | {'int': 4088} |
| `chromeRenderers` | {'int': 4088} |
| `chromeTabs` | {'int': 4088} |
| `chromeTabsProbedProfiles` | {'int': 4088} |
| `chromeUtilityPssKb` | {'int': 4088} |
| `desktopPssKb` | {'int': 4088} |
| `hostPssKb` | {'int': 4088} |
| `kind` | {'str': 4088} |
| `memAvailableKb` | {'int': 4088} |
| `memTotalKb` | {'int': 4088} |
| `otherPssKb` | {'int': 4088} |
| `processes` | {'int': 4088} |
| `pssFallbackProcesses` | {'int': 4088} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4088} |
| `boundedLogPssKb` | {'int': 4088} |
| `boxNodeOtherPssKb` | {'int': 4088} |
| `cookiePersistPssKb` | {'int': 4088} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4088} |
| `execDaemonWindowProcesses` | {'int': 4088} |
| `execDaemonWindowPssKb` | {'int': 4088} |
| `kind` | {'str': 4088} |
| `playwrightServerPssKb` | {'int': 4088} |
| `playwrightWorkerPssKb` | {'int': 4088} |
| `sandHostPssKb` | {'int': 4088} |
| `sessionSyncPssKb` | {'int': 4088} |
| `supervisorPssKb` | {'int': 4088} |
| `uaGovernorPssKb` | {'int': 4088} |
| `unrecognizedNodeProcesses` | {'int': 4088} |
| `unrecognizedNodePssKb` | {'int': 4088} |
| `webBotAuthPssKb` | {'int': 4088} |
| `windowRouterPssKb` | {'int': 4088} |
| `xfcePanelPssKb` | {'int': 4088} |
| `xvfbPssKb` | {'int': 4088} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4088 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
