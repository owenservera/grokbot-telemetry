# sandbox_telemetry_parse — 2026-12-22 18:54:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7814785 lines=16953
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7624 |
| `process_role_sample` | 7624 |
| `store_fuse_start` | 1693 |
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
| `chromeBrowserPssKb` | {'int': 7624} |
| `chromeGpuPssKb` | {'int': 7624} |
| `chromeOtherPssKb` | {'int': 7624} |
| `chromeProcesses` | {'int': 7624} |
| `chromeProfiles` | {'int': 7624} |
| `chromeRendererMaxPssKb` | {'int': 7624} |
| `chromeRendererPssKb` | {'int': 7624} |
| `chromeRenderers` | {'int': 7624} |
| `chromeTabs` | {'int': 7624} |
| `chromeTabsProbedProfiles` | {'int': 7624} |
| `chromeUtilityPssKb` | {'int': 7624} |
| `desktopPssKb` | {'int': 7624} |
| `hostPssKb` | {'int': 7624} |
| `kind` | {'str': 7624} |
| `memAvailableKb` | {'int': 7624} |
| `memTotalKb` | {'int': 7624} |
| `otherPssKb` | {'int': 7624} |
| `processes` | {'int': 7624} |
| `pssFallbackProcesses` | {'int': 7624} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7624} |
| `boundedLogPssKb` | {'int': 7624} |
| `boxNodeOtherPssKb` | {'int': 7624} |
| `cookiePersistPssKb` | {'int': 7624} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7624} |
| `execDaemonWindowProcesses` | {'int': 7624} |
| `execDaemonWindowPssKb` | {'int': 7624} |
| `kind` | {'str': 7624} |
| `playwrightServerPssKb` | {'int': 7624} |
| `playwrightWorkerPssKb` | {'int': 7624} |
| `sandHostPssKb` | {'int': 7624} |
| `sessionSyncPssKb` | {'int': 7624} |
| `supervisorPssKb` | {'int': 7624} |
| `uaGovernorPssKb` | {'int': 7624} |
| `unrecognizedNodeProcesses` | {'int': 7624} |
| `unrecognizedNodePssKb` | {'int': 7624} |
| `webBotAuthPssKb` | {'int': 7624} |
| `windowRouterPssKb` | {'int': 7624} |
| `xfcePanelPssKb` | {'int': 7624} |
| `xvfbPssKb` | {'int': 7624} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1693} |
| `kind` | {'str': 1693} |
| `source` | {'str': 1693} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7624 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
