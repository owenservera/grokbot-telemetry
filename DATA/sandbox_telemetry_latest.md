# sandbox_telemetry_parse — 2026-12-16 07:52:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3424159 lines=7491
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3338 |
| `process_role_sample` | 3338 |
| `store_fuse_start` | 805 |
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
| `chromeBrowserPssKb` | {'int': 3338} |
| `chromeGpuPssKb` | {'int': 3338} |
| `chromeOtherPssKb` | {'int': 3338} |
| `chromeProcesses` | {'int': 3338} |
| `chromeProfiles` | {'int': 3338} |
| `chromeRendererMaxPssKb` | {'int': 3338} |
| `chromeRendererPssKb` | {'int': 3338} |
| `chromeRenderers` | {'int': 3338} |
| `chromeTabs` | {'int': 3338} |
| `chromeTabsProbedProfiles` | {'int': 3338} |
| `chromeUtilityPssKb` | {'int': 3338} |
| `desktopPssKb` | {'int': 3338} |
| `hostPssKb` | {'int': 3338} |
| `kind` | {'str': 3338} |
| `memAvailableKb` | {'int': 3338} |
| `memTotalKb` | {'int': 3338} |
| `otherPssKb` | {'int': 3338} |
| `processes` | {'int': 3338} |
| `pssFallbackProcesses` | {'int': 3338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3338} |
| `boundedLogPssKb` | {'int': 3338} |
| `boxNodeOtherPssKb` | {'int': 3338} |
| `cookiePersistPssKb` | {'int': 3338} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3338} |
| `execDaemonWindowProcesses` | {'int': 3338} |
| `execDaemonWindowPssKb` | {'int': 3338} |
| `kind` | {'str': 3338} |
| `playwrightServerPssKb` | {'int': 3338} |
| `playwrightWorkerPssKb` | {'int': 3338} |
| `sandHostPssKb` | {'int': 3338} |
| `sessionSyncPssKb` | {'int': 3338} |
| `supervisorPssKb` | {'int': 3338} |
| `uaGovernorPssKb` | {'int': 3338} |
| `unrecognizedNodeProcesses` | {'int': 3338} |
| `unrecognizedNodePssKb` | {'int': 3338} |
| `webBotAuthPssKb` | {'int': 3338} |
| `windowRouterPssKb` | {'int': 3338} |
| `xfcePanelPssKb` | {'int': 3338} |
| `xvfbPssKb` | {'int': 3338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
