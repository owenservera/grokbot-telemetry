# sandbox_telemetry_parse — 2026-12-17 20:40:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5108177 lines=11091
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4980 |
| `process_role_sample` | 4980 |
| `store_fuse_start` | 1121 |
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
| `chromeBrowserPssKb` | {'int': 4980} |
| `chromeGpuPssKb` | {'int': 4980} |
| `chromeOtherPssKb` | {'int': 4980} |
| `chromeProcesses` | {'int': 4980} |
| `chromeProfiles` | {'int': 4980} |
| `chromeRendererMaxPssKb` | {'int': 4980} |
| `chromeRendererPssKb` | {'int': 4980} |
| `chromeRenderers` | {'int': 4980} |
| `chromeTabs` | {'int': 4980} |
| `chromeTabsProbedProfiles` | {'int': 4980} |
| `chromeUtilityPssKb` | {'int': 4980} |
| `desktopPssKb` | {'int': 4980} |
| `hostPssKb` | {'int': 4980} |
| `kind` | {'str': 4980} |
| `memAvailableKb` | {'int': 4980} |
| `memTotalKb` | {'int': 4980} |
| `otherPssKb` | {'int': 4980} |
| `processes` | {'int': 4980} |
| `pssFallbackProcesses` | {'int': 4980} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4980} |
| `boundedLogPssKb` | {'int': 4980} |
| `boxNodeOtherPssKb` | {'int': 4980} |
| `cookiePersistPssKb` | {'int': 4980} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4980} |
| `execDaemonWindowProcesses` | {'int': 4980} |
| `execDaemonWindowPssKb` | {'int': 4980} |
| `kind` | {'str': 4980} |
| `playwrightServerPssKb` | {'int': 4980} |
| `playwrightWorkerPssKb` | {'int': 4980} |
| `sandHostPssKb` | {'int': 4980} |
| `sessionSyncPssKb` | {'int': 4980} |
| `supervisorPssKb` | {'int': 4980} |
| `uaGovernorPssKb` | {'int': 4980} |
| `unrecognizedNodeProcesses` | {'int': 4980} |
| `unrecognizedNodePssKb` | {'int': 4980} |
| `webBotAuthPssKb` | {'int': 4980} |
| `windowRouterPssKb` | {'int': 4980} |
| `xfcePanelPssKb` | {'int': 4980} |
| `xvfbPssKb` | {'int': 4980} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1121} |
| `kind` | {'str': 1121} |
| `source` | {'str': 1121} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4980 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
