# sandbox_telemetry_parse — 2026-12-17 07:01:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4479234 lines=9742
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4367 |
| `process_role_sample` | 4367 |
| `store_fuse_start` | 998 |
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
| `chromeBrowserPssKb` | {'int': 4367} |
| `chromeGpuPssKb` | {'int': 4367} |
| `chromeOtherPssKb` | {'int': 4367} |
| `chromeProcesses` | {'int': 4367} |
| `chromeProfiles` | {'int': 4367} |
| `chromeRendererMaxPssKb` | {'int': 4367} |
| `chromeRendererPssKb` | {'int': 4367} |
| `chromeRenderers` | {'int': 4367} |
| `chromeTabs` | {'int': 4367} |
| `chromeTabsProbedProfiles` | {'int': 4367} |
| `chromeUtilityPssKb` | {'int': 4367} |
| `desktopPssKb` | {'int': 4367} |
| `hostPssKb` | {'int': 4367} |
| `kind` | {'str': 4367} |
| `memAvailableKb` | {'int': 4367} |
| `memTotalKb` | {'int': 4367} |
| `otherPssKb` | {'int': 4367} |
| `processes` | {'int': 4367} |
| `pssFallbackProcesses` | {'int': 4367} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4367} |
| `boundedLogPssKb` | {'int': 4367} |
| `boxNodeOtherPssKb` | {'int': 4367} |
| `cookiePersistPssKb` | {'int': 4367} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4367} |
| `execDaemonWindowProcesses` | {'int': 4367} |
| `execDaemonWindowPssKb` | {'int': 4367} |
| `kind` | {'str': 4367} |
| `playwrightServerPssKb` | {'int': 4367} |
| `playwrightWorkerPssKb` | {'int': 4367} |
| `sandHostPssKb` | {'int': 4367} |
| `sessionSyncPssKb` | {'int': 4367} |
| `supervisorPssKb` | {'int': 4367} |
| `uaGovernorPssKb` | {'int': 4367} |
| `unrecognizedNodeProcesses` | {'int': 4367} |
| `unrecognizedNodePssKb` | {'int': 4367} |
| `webBotAuthPssKb` | {'int': 4367} |
| `windowRouterPssKb` | {'int': 4367} |
| `xfcePanelPssKb` | {'int': 4367} |
| `xvfbPssKb` | {'int': 4367} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 998} |
| `kind` | {'str': 998} |
| `source` | {'str': 998} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4367 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
