# sandbox_telemetry_parse — 2026-12-17 12:19:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4731126 lines=10276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4613 |
| `process_role_sample` | 4613 |
| `store_fuse_start` | 1040 |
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
| `chromeBrowserPssKb` | {'int': 4613} |
| `chromeGpuPssKb` | {'int': 4613} |
| `chromeOtherPssKb` | {'int': 4613} |
| `chromeProcesses` | {'int': 4613} |
| `chromeProfiles` | {'int': 4613} |
| `chromeRendererMaxPssKb` | {'int': 4613} |
| `chromeRendererPssKb` | {'int': 4613} |
| `chromeRenderers` | {'int': 4613} |
| `chromeTabs` | {'int': 4613} |
| `chromeTabsProbedProfiles` | {'int': 4613} |
| `chromeUtilityPssKb` | {'int': 4613} |
| `desktopPssKb` | {'int': 4613} |
| `hostPssKb` | {'int': 4613} |
| `kind` | {'str': 4613} |
| `memAvailableKb` | {'int': 4613} |
| `memTotalKb` | {'int': 4613} |
| `otherPssKb` | {'int': 4613} |
| `processes` | {'int': 4613} |
| `pssFallbackProcesses` | {'int': 4613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4613} |
| `boundedLogPssKb` | {'int': 4613} |
| `boxNodeOtherPssKb` | {'int': 4613} |
| `cookiePersistPssKb` | {'int': 4613} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4613} |
| `execDaemonWindowProcesses` | {'int': 4613} |
| `execDaemonWindowPssKb` | {'int': 4613} |
| `kind` | {'str': 4613} |
| `playwrightServerPssKb` | {'int': 4613} |
| `playwrightWorkerPssKb` | {'int': 4613} |
| `sandHostPssKb` | {'int': 4613} |
| `sessionSyncPssKb` | {'int': 4613} |
| `supervisorPssKb` | {'int': 4613} |
| `uaGovernorPssKb` | {'int': 4613} |
| `unrecognizedNodeProcesses` | {'int': 4613} |
| `unrecognizedNodePssKb` | {'int': 4613} |
| `webBotAuthPssKb` | {'int': 4613} |
| `windowRouterPssKb` | {'int': 4613} |
| `xfcePanelPssKb` | {'int': 4613} |
| `xvfbPssKb` | {'int': 4613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1040} |
| `kind` | {'str': 1040} |
| `source` | {'str': 1040} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
