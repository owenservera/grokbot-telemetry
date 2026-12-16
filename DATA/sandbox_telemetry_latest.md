# sandbox_telemetry_parse — 2026-12-16 07:32:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3403919 lines=7451
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3318 |
| `process_role_sample` | 3318 |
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
| `chromeBrowserPssKb` | {'int': 3318} |
| `chromeGpuPssKb` | {'int': 3318} |
| `chromeOtherPssKb` | {'int': 3318} |
| `chromeProcesses` | {'int': 3318} |
| `chromeProfiles` | {'int': 3318} |
| `chromeRendererMaxPssKb` | {'int': 3318} |
| `chromeRendererPssKb` | {'int': 3318} |
| `chromeRenderers` | {'int': 3318} |
| `chromeTabs` | {'int': 3318} |
| `chromeTabsProbedProfiles` | {'int': 3318} |
| `chromeUtilityPssKb` | {'int': 3318} |
| `desktopPssKb` | {'int': 3318} |
| `hostPssKb` | {'int': 3318} |
| `kind` | {'str': 3318} |
| `memAvailableKb` | {'int': 3318} |
| `memTotalKb` | {'int': 3318} |
| `otherPssKb` | {'int': 3318} |
| `processes` | {'int': 3318} |
| `pssFallbackProcesses` | {'int': 3318} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3318} |
| `boundedLogPssKb` | {'int': 3318} |
| `boxNodeOtherPssKb` | {'int': 3318} |
| `cookiePersistPssKb` | {'int': 3318} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3318} |
| `execDaemonWindowProcesses` | {'int': 3318} |
| `execDaemonWindowPssKb` | {'int': 3318} |
| `kind` | {'str': 3318} |
| `playwrightServerPssKb` | {'int': 3318} |
| `playwrightWorkerPssKb` | {'int': 3318} |
| `sandHostPssKb` | {'int': 3318} |
| `sessionSyncPssKb` | {'int': 3318} |
| `supervisorPssKb` | {'int': 3318} |
| `uaGovernorPssKb` | {'int': 3318} |
| `unrecognizedNodeProcesses` | {'int': 3318} |
| `unrecognizedNodePssKb` | {'int': 3318} |
| `webBotAuthPssKb` | {'int': 3318} |
| `windowRouterPssKb` | {'int': 3318} |
| `xfcePanelPssKb` | {'int': 3318} |
| `xvfbPssKb` | {'int': 3318} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3318 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
