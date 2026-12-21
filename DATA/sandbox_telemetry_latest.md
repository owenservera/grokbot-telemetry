# sandbox_telemetry_parse — 2026-12-21 20:21:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6879283 lines=14919
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6712 |
| `process_role_sample` | 6712 |
| `store_fuse_start` | 1483 |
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
| `chromeBrowserPssKb` | {'int': 6712} |
| `chromeGpuPssKb` | {'int': 6712} |
| `chromeOtherPssKb` | {'int': 6712} |
| `chromeProcesses` | {'int': 6712} |
| `chromeProfiles` | {'int': 6712} |
| `chromeRendererMaxPssKb` | {'int': 6712} |
| `chromeRendererPssKb` | {'int': 6712} |
| `chromeRenderers` | {'int': 6712} |
| `chromeTabs` | {'int': 6712} |
| `chromeTabsProbedProfiles` | {'int': 6712} |
| `chromeUtilityPssKb` | {'int': 6712} |
| `desktopPssKb` | {'int': 6712} |
| `hostPssKb` | {'int': 6712} |
| `kind` | {'str': 6712} |
| `memAvailableKb` | {'int': 6712} |
| `memTotalKb` | {'int': 6712} |
| `otherPssKb` | {'int': 6712} |
| `processes` | {'int': 6712} |
| `pssFallbackProcesses` | {'int': 6712} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6712} |
| `boundedLogPssKb` | {'int': 6712} |
| `boxNodeOtherPssKb` | {'int': 6712} |
| `cookiePersistPssKb` | {'int': 6712} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6712} |
| `execDaemonWindowProcesses` | {'int': 6712} |
| `execDaemonWindowPssKb` | {'int': 6712} |
| `kind` | {'str': 6712} |
| `playwrightServerPssKb` | {'int': 6712} |
| `playwrightWorkerPssKb` | {'int': 6712} |
| `sandHostPssKb` | {'int': 6712} |
| `sessionSyncPssKb` | {'int': 6712} |
| `supervisorPssKb` | {'int': 6712} |
| `uaGovernorPssKb` | {'int': 6712} |
| `unrecognizedNodeProcesses` | {'int': 6712} |
| `unrecognizedNodePssKb` | {'int': 6712} |
| `webBotAuthPssKb` | {'int': 6712} |
| `windowRouterPssKb` | {'int': 6712} |
| `xfcePanelPssKb` | {'int': 6712} |
| `xvfbPssKb` | {'int': 6712} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1483} |
| `kind` | {'str': 1483} |
| `source` | {'str': 1483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6712 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
