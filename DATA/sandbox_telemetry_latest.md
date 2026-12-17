# sandbox_telemetry_parse — 2026-12-17 02:39:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4281946 lines=9316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4175 |
| `process_role_sample` | 4175 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4175} |
| `chromeGpuPssKb` | {'int': 4175} |
| `chromeOtherPssKb` | {'int': 4175} |
| `chromeProcesses` | {'int': 4175} |
| `chromeProfiles` | {'int': 4175} |
| `chromeRendererMaxPssKb` | {'int': 4175} |
| `chromeRendererPssKb` | {'int': 4175} |
| `chromeRenderers` | {'int': 4175} |
| `chromeTabs` | {'int': 4175} |
| `chromeTabsProbedProfiles` | {'int': 4175} |
| `chromeUtilityPssKb` | {'int': 4175} |
| `desktopPssKb` | {'int': 4175} |
| `hostPssKb` | {'int': 4175} |
| `kind` | {'str': 4175} |
| `memAvailableKb` | {'int': 4175} |
| `memTotalKb` | {'int': 4175} |
| `otherPssKb` | {'int': 4175} |
| `processes` | {'int': 4175} |
| `pssFallbackProcesses` | {'int': 4175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4175} |
| `boundedLogPssKb` | {'int': 4175} |
| `boxNodeOtherPssKb` | {'int': 4175} |
| `cookiePersistPssKb` | {'int': 4175} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4175} |
| `execDaemonWindowProcesses` | {'int': 4175} |
| `execDaemonWindowPssKb` | {'int': 4175} |
| `kind` | {'str': 4175} |
| `playwrightServerPssKb` | {'int': 4175} |
| `playwrightWorkerPssKb` | {'int': 4175} |
| `sandHostPssKb` | {'int': 4175} |
| `sessionSyncPssKb` | {'int': 4175} |
| `supervisorPssKb` | {'int': 4175} |
| `uaGovernorPssKb` | {'int': 4175} |
| `unrecognizedNodeProcesses` | {'int': 4175} |
| `unrecognizedNodePssKb` | {'int': 4175} |
| `webBotAuthPssKb` | {'int': 4175} |
| `windowRouterPssKb` | {'int': 4175} |
| `xfcePanelPssKb` | {'int': 4175} |
| `xvfbPssKb` | {'int': 4175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
