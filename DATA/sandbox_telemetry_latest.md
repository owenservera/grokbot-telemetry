# sandbox_telemetry_parse — 2026-12-22 10:33:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7478291 lines=16221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7297 |
| `process_role_sample` | 7297 |
| `store_fuse_start` | 1615 |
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
| `chromeBrowserPssKb` | {'int': 7297} |
| `chromeGpuPssKb` | {'int': 7297} |
| `chromeOtherPssKb` | {'int': 7297} |
| `chromeProcesses` | {'int': 7297} |
| `chromeProfiles` | {'int': 7297} |
| `chromeRendererMaxPssKb` | {'int': 7297} |
| `chromeRendererPssKb` | {'int': 7297} |
| `chromeRenderers` | {'int': 7297} |
| `chromeTabs` | {'int': 7297} |
| `chromeTabsProbedProfiles` | {'int': 7297} |
| `chromeUtilityPssKb` | {'int': 7297} |
| `desktopPssKb` | {'int': 7297} |
| `hostPssKb` | {'int': 7297} |
| `kind` | {'str': 7297} |
| `memAvailableKb` | {'int': 7297} |
| `memTotalKb` | {'int': 7297} |
| `otherPssKb` | {'int': 7297} |
| `processes` | {'int': 7297} |
| `pssFallbackProcesses` | {'int': 7297} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7297} |
| `boundedLogPssKb` | {'int': 7297} |
| `boxNodeOtherPssKb` | {'int': 7297} |
| `cookiePersistPssKb` | {'int': 7297} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7297} |
| `execDaemonWindowProcesses` | {'int': 7297} |
| `execDaemonWindowPssKb` | {'int': 7297} |
| `kind` | {'str': 7297} |
| `playwrightServerPssKb` | {'int': 7297} |
| `playwrightWorkerPssKb` | {'int': 7297} |
| `sandHostPssKb` | {'int': 7297} |
| `sessionSyncPssKb` | {'int': 7297} |
| `supervisorPssKb` | {'int': 7297} |
| `uaGovernorPssKb` | {'int': 7297} |
| `unrecognizedNodeProcesses` | {'int': 7297} |
| `unrecognizedNodePssKb` | {'int': 7297} |
| `webBotAuthPssKb` | {'int': 7297} |
| `windowRouterPssKb` | {'int': 7297} |
| `xfcePanelPssKb` | {'int': 7297} |
| `xvfbPssKb` | {'int': 7297} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1615} |
| `kind` | {'str': 1615} |
| `source` | {'str': 1615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7297 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
