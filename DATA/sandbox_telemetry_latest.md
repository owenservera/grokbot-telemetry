# sandbox_telemetry_parse — 2026-12-15 07:45:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2385502 lines=5236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2328 |
| `process_role_sample` | 2328 |
| `store_fuse_start` | 572 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2328} |
| `chromeGpuPssKb` | {'int': 2328} |
| `chromeOtherPssKb` | {'int': 2328} |
| `chromeProcesses` | {'int': 2328} |
| `chromeProfiles` | {'int': 2328} |
| `chromeRendererMaxPssKb` | {'int': 2328} |
| `chromeRendererPssKb` | {'int': 2328} |
| `chromeRenderers` | {'int': 2328} |
| `chromeTabs` | {'int': 2328} |
| `chromeTabsProbedProfiles` | {'int': 2328} |
| `chromeUtilityPssKb` | {'int': 2328} |
| `desktopPssKb` | {'int': 2328} |
| `hostPssKb` | {'int': 2328} |
| `kind` | {'str': 2328} |
| `memAvailableKb` | {'int': 2328} |
| `memTotalKb` | {'int': 2328} |
| `otherPssKb` | {'int': 2328} |
| `processes` | {'int': 2328} |
| `pssFallbackProcesses` | {'int': 2328} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2328} |
| `boundedLogPssKb` | {'int': 2328} |
| `boxNodeOtherPssKb` | {'int': 2328} |
| `cookiePersistPssKb` | {'int': 2328} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2328} |
| `execDaemonWindowProcesses` | {'int': 2328} |
| `execDaemonWindowPssKb` | {'int': 2328} |
| `kind` | {'str': 2328} |
| `playwrightServerPssKb` | {'int': 2328} |
| `playwrightWorkerPssKb` | {'int': 2328} |
| `sandHostPssKb` | {'int': 2328} |
| `sessionSyncPssKb` | {'int': 2328} |
| `supervisorPssKb` | {'int': 2328} |
| `uaGovernorPssKb` | {'int': 2328} |
| `unrecognizedNodeProcesses` | {'int': 2328} |
| `unrecognizedNodePssKb` | {'int': 2328} |
| `webBotAuthPssKb` | {'int': 2328} |
| `windowRouterPssKb` | {'int': 2328} |
| `xfcePanelPssKb` | {'int': 2328} |
| `xvfbPssKb` | {'int': 2328} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 572} |
| `kind` | {'str': 572} |
| `source` | {'str': 572} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2328 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
