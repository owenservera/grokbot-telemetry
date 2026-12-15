# sandbox_telemetry_parse — 2026-12-15 09:16:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2444427 lines=5368
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2385 |
| `process_role_sample` | 2385 |
| `store_fuse_start` | 590 |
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
| `chromeBrowserPssKb` | {'int': 2385} |
| `chromeGpuPssKb` | {'int': 2385} |
| `chromeOtherPssKb` | {'int': 2385} |
| `chromeProcesses` | {'int': 2385} |
| `chromeProfiles` | {'int': 2385} |
| `chromeRendererMaxPssKb` | {'int': 2385} |
| `chromeRendererPssKb` | {'int': 2385} |
| `chromeRenderers` | {'int': 2385} |
| `chromeTabs` | {'int': 2385} |
| `chromeTabsProbedProfiles` | {'int': 2385} |
| `chromeUtilityPssKb` | {'int': 2385} |
| `desktopPssKb` | {'int': 2385} |
| `hostPssKb` | {'int': 2385} |
| `kind` | {'str': 2385} |
| `memAvailableKb` | {'int': 2385} |
| `memTotalKb` | {'int': 2385} |
| `otherPssKb` | {'int': 2385} |
| `processes` | {'int': 2385} |
| `pssFallbackProcesses` | {'int': 2385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2385} |
| `boundedLogPssKb` | {'int': 2385} |
| `boxNodeOtherPssKb` | {'int': 2385} |
| `cookiePersistPssKb` | {'int': 2385} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2385} |
| `execDaemonWindowProcesses` | {'int': 2385} |
| `execDaemonWindowPssKb` | {'int': 2385} |
| `kind` | {'str': 2385} |
| `playwrightServerPssKb` | {'int': 2385} |
| `playwrightWorkerPssKb` | {'int': 2385} |
| `sandHostPssKb` | {'int': 2385} |
| `sessionSyncPssKb` | {'int': 2385} |
| `supervisorPssKb` | {'int': 2385} |
| `uaGovernorPssKb` | {'int': 2385} |
| `unrecognizedNodeProcesses` | {'int': 2385} |
| `unrecognizedNodePssKb` | {'int': 2385} |
| `webBotAuthPssKb` | {'int': 2385} |
| `windowRouterPssKb` | {'int': 2385} |
| `xfcePanelPssKb` | {'int': 2385} |
| `xvfbPssKb` | {'int': 2385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 590} |
| `kind` | {'str': 590} |
| `source` | {'str': 590} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
