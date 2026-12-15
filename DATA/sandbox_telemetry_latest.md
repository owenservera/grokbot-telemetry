# sandbox_telemetry_parse — 2026-12-15 01:55:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2136804 lines=4696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2086 |
| `process_role_sample` | 2086 |
| `store_fuse_start` | 516 |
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
| `chromeBrowserPssKb` | {'int': 2086} |
| `chromeGpuPssKb` | {'int': 2086} |
| `chromeOtherPssKb` | {'int': 2086} |
| `chromeProcesses` | {'int': 2086} |
| `chromeProfiles` | {'int': 2086} |
| `chromeRendererMaxPssKb` | {'int': 2086} |
| `chromeRendererPssKb` | {'int': 2086} |
| `chromeRenderers` | {'int': 2086} |
| `chromeTabs` | {'int': 2086} |
| `chromeTabsProbedProfiles` | {'int': 2086} |
| `chromeUtilityPssKb` | {'int': 2086} |
| `desktopPssKb` | {'int': 2086} |
| `hostPssKb` | {'int': 2086} |
| `kind` | {'str': 2086} |
| `memAvailableKb` | {'int': 2086} |
| `memTotalKb` | {'int': 2086} |
| `otherPssKb` | {'int': 2086} |
| `processes` | {'int': 2086} |
| `pssFallbackProcesses` | {'int': 2086} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2086} |
| `boundedLogPssKb` | {'int': 2086} |
| `boxNodeOtherPssKb` | {'int': 2086} |
| `cookiePersistPssKb` | {'int': 2086} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2086} |
| `execDaemonWindowProcesses` | {'int': 2086} |
| `execDaemonWindowPssKb` | {'int': 2086} |
| `kind` | {'str': 2086} |
| `playwrightServerPssKb` | {'int': 2086} |
| `playwrightWorkerPssKb` | {'int': 2086} |
| `sandHostPssKb` | {'int': 2086} |
| `sessionSyncPssKb` | {'int': 2086} |
| `supervisorPssKb` | {'int': 2086} |
| `uaGovernorPssKb` | {'int': 2086} |
| `unrecognizedNodeProcesses` | {'int': 2086} |
| `unrecognizedNodePssKb` | {'int': 2086} |
| `webBotAuthPssKb` | {'int': 2086} |
| `windowRouterPssKb` | {'int': 2086} |
| `xfcePanelPssKb` | {'int': 2086} |
| `xvfbPssKb` | {'int': 2086} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 516} |
| `kind` | {'str': 516} |
| `source` | {'str': 516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2086 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
