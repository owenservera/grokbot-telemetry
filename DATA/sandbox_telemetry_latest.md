# sandbox_telemetry_parse — 2026-12-15 14:22:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2668632 lines=5857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2603 |
| `process_role_sample` | 2603 |
| `store_fuse_start` | 643 |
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
| `chromeBrowserPssKb` | {'int': 2603} |
| `chromeGpuPssKb` | {'int': 2603} |
| `chromeOtherPssKb` | {'int': 2603} |
| `chromeProcesses` | {'int': 2603} |
| `chromeProfiles` | {'int': 2603} |
| `chromeRendererMaxPssKb` | {'int': 2603} |
| `chromeRendererPssKb` | {'int': 2603} |
| `chromeRenderers` | {'int': 2603} |
| `chromeTabs` | {'int': 2603} |
| `chromeTabsProbedProfiles` | {'int': 2603} |
| `chromeUtilityPssKb` | {'int': 2603} |
| `desktopPssKb` | {'int': 2603} |
| `hostPssKb` | {'int': 2603} |
| `kind` | {'str': 2603} |
| `memAvailableKb` | {'int': 2603} |
| `memTotalKb` | {'int': 2603} |
| `otherPssKb` | {'int': 2603} |
| `processes` | {'int': 2603} |
| `pssFallbackProcesses` | {'int': 2603} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2603} |
| `boundedLogPssKb` | {'int': 2603} |
| `boxNodeOtherPssKb` | {'int': 2603} |
| `cookiePersistPssKb` | {'int': 2603} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2603} |
| `execDaemonWindowProcesses` | {'int': 2603} |
| `execDaemonWindowPssKb` | {'int': 2603} |
| `kind` | {'str': 2603} |
| `playwrightServerPssKb` | {'int': 2603} |
| `playwrightWorkerPssKb` | {'int': 2603} |
| `sandHostPssKb` | {'int': 2603} |
| `sessionSyncPssKb` | {'int': 2603} |
| `supervisorPssKb` | {'int': 2603} |
| `uaGovernorPssKb` | {'int': 2603} |
| `unrecognizedNodeProcesses` | {'int': 2603} |
| `unrecognizedNodePssKb` | {'int': 2603} |
| `webBotAuthPssKb` | {'int': 2603} |
| `windowRouterPssKb` | {'int': 2603} |
| `xfcePanelPssKb` | {'int': 2603} |
| `xvfbPssKb` | {'int': 2603} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 643} |
| `kind` | {'str': 643} |
| `source` | {'str': 643} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2603 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
