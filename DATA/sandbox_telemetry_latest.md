# sandbox_telemetry_parse — 2026-12-18 14:37:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5877309 lines=12750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5732 |
| `process_role_sample` | 5732 |
| `store_fuse_start` | 1276 |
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
| `chromeBrowserPssKb` | {'int': 5732} |
| `chromeGpuPssKb` | {'int': 5732} |
| `chromeOtherPssKb` | {'int': 5732} |
| `chromeProcesses` | {'int': 5732} |
| `chromeProfiles` | {'int': 5732} |
| `chromeRendererMaxPssKb` | {'int': 5732} |
| `chromeRendererPssKb` | {'int': 5732} |
| `chromeRenderers` | {'int': 5732} |
| `chromeTabs` | {'int': 5732} |
| `chromeTabsProbedProfiles` | {'int': 5732} |
| `chromeUtilityPssKb` | {'int': 5732} |
| `desktopPssKb` | {'int': 5732} |
| `hostPssKb` | {'int': 5732} |
| `kind` | {'str': 5732} |
| `memAvailableKb` | {'int': 5732} |
| `memTotalKb` | {'int': 5732} |
| `otherPssKb` | {'int': 5732} |
| `processes` | {'int': 5732} |
| `pssFallbackProcesses` | {'int': 5732} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5732} |
| `boundedLogPssKb` | {'int': 5732} |
| `boxNodeOtherPssKb` | {'int': 5732} |
| `cookiePersistPssKb` | {'int': 5732} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5732} |
| `execDaemonWindowProcesses` | {'int': 5732} |
| `execDaemonWindowPssKb` | {'int': 5732} |
| `kind` | {'str': 5732} |
| `playwrightServerPssKb` | {'int': 5732} |
| `playwrightWorkerPssKb` | {'int': 5732} |
| `sandHostPssKb` | {'int': 5732} |
| `sessionSyncPssKb` | {'int': 5732} |
| `supervisorPssKb` | {'int': 5732} |
| `uaGovernorPssKb` | {'int': 5732} |
| `unrecognizedNodeProcesses` | {'int': 5732} |
| `unrecognizedNodePssKb` | {'int': 5732} |
| `webBotAuthPssKb` | {'int': 5732} |
| `windowRouterPssKb` | {'int': 5732} |
| `xfcePanelPssKb` | {'int': 5732} |
| `xvfbPssKb` | {'int': 5732} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1276} |
| `kind` | {'str': 1276} |
| `source` | {'str': 1276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5732 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
