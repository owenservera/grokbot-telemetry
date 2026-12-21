# sandbox_telemetry_parse — 2026-12-21 20:46:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6903647 lines=14970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6736 |
| `process_role_sample` | 6736 |
| `store_fuse_start` | 1486 |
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
| `chromeBrowserPssKb` | {'int': 6736} |
| `chromeGpuPssKb` | {'int': 6736} |
| `chromeOtherPssKb` | {'int': 6736} |
| `chromeProcesses` | {'int': 6736} |
| `chromeProfiles` | {'int': 6736} |
| `chromeRendererMaxPssKb` | {'int': 6736} |
| `chromeRendererPssKb` | {'int': 6736} |
| `chromeRenderers` | {'int': 6736} |
| `chromeTabs` | {'int': 6736} |
| `chromeTabsProbedProfiles` | {'int': 6736} |
| `chromeUtilityPssKb` | {'int': 6736} |
| `desktopPssKb` | {'int': 6736} |
| `hostPssKb` | {'int': 6736} |
| `kind` | {'str': 6736} |
| `memAvailableKb` | {'int': 6736} |
| `memTotalKb` | {'int': 6736} |
| `otherPssKb` | {'int': 6736} |
| `processes` | {'int': 6736} |
| `pssFallbackProcesses` | {'int': 6736} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6736} |
| `boundedLogPssKb` | {'int': 6736} |
| `boxNodeOtherPssKb` | {'int': 6736} |
| `cookiePersistPssKb` | {'int': 6736} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6736} |
| `execDaemonWindowProcesses` | {'int': 6736} |
| `execDaemonWindowPssKb` | {'int': 6736} |
| `kind` | {'str': 6736} |
| `playwrightServerPssKb` | {'int': 6736} |
| `playwrightWorkerPssKb` | {'int': 6736} |
| `sandHostPssKb` | {'int': 6736} |
| `sessionSyncPssKb` | {'int': 6736} |
| `supervisorPssKb` | {'int': 6736} |
| `uaGovernorPssKb` | {'int': 6736} |
| `unrecognizedNodeProcesses` | {'int': 6736} |
| `unrecognizedNodePssKb` | {'int': 6736} |
| `webBotAuthPssKb` | {'int': 6736} |
| `windowRouterPssKb` | {'int': 6736} |
| `xfcePanelPssKb` | {'int': 6736} |
| `xvfbPssKb` | {'int': 6736} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1486} |
| `kind` | {'str': 1486} |
| `source` | {'str': 1486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6736 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
