# sandbox_telemetry_parse — 2026-12-17 01:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4221234 lines=9184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4116 |
| `process_role_sample` | 4116 |
| `store_fuse_start` | 942 |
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
| `chromeBrowserPssKb` | {'int': 4116} |
| `chromeGpuPssKb` | {'int': 4116} |
| `chromeOtherPssKb` | {'int': 4116} |
| `chromeProcesses` | {'int': 4116} |
| `chromeProfiles` | {'int': 4116} |
| `chromeRendererMaxPssKb` | {'int': 4116} |
| `chromeRendererPssKb` | {'int': 4116} |
| `chromeRenderers` | {'int': 4116} |
| `chromeTabs` | {'int': 4116} |
| `chromeTabsProbedProfiles` | {'int': 4116} |
| `chromeUtilityPssKb` | {'int': 4116} |
| `desktopPssKb` | {'int': 4116} |
| `hostPssKb` | {'int': 4116} |
| `kind` | {'str': 4116} |
| `memAvailableKb` | {'int': 4116} |
| `memTotalKb` | {'int': 4116} |
| `otherPssKb` | {'int': 4116} |
| `processes` | {'int': 4116} |
| `pssFallbackProcesses` | {'int': 4116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4116} |
| `boundedLogPssKb` | {'int': 4116} |
| `boxNodeOtherPssKb` | {'int': 4116} |
| `cookiePersistPssKb` | {'int': 4116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4116} |
| `execDaemonWindowProcesses` | {'int': 4116} |
| `execDaemonWindowPssKb` | {'int': 4116} |
| `kind` | {'str': 4116} |
| `playwrightServerPssKb` | {'int': 4116} |
| `playwrightWorkerPssKb` | {'int': 4116} |
| `sandHostPssKb` | {'int': 4116} |
| `sessionSyncPssKb` | {'int': 4116} |
| `supervisorPssKb` | {'int': 4116} |
| `uaGovernorPssKb` | {'int': 4116} |
| `unrecognizedNodeProcesses` | {'int': 4116} |
| `unrecognizedNodePssKb` | {'int': 4116} |
| `webBotAuthPssKb` | {'int': 4116} |
| `windowRouterPssKb` | {'int': 4116} |
| `xfcePanelPssKb` | {'int': 4116} |
| `xvfbPssKb` | {'int': 4116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 942} |
| `kind` | {'str': 942} |
| `source` | {'str': 942} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
