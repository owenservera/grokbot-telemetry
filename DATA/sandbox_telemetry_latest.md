# sandbox_telemetry_parse — 2026-12-23 07:31:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8355681 lines=18113
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8151 |
| `process_role_sample` | 8151 |
| `store_fuse_start` | 1799 |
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
| `chromeBrowserPssKb` | {'int': 8151} |
| `chromeGpuPssKb` | {'int': 8151} |
| `chromeOtherPssKb` | {'int': 8151} |
| `chromeProcesses` | {'int': 8151} |
| `chromeProfiles` | {'int': 8151} |
| `chromeRendererMaxPssKb` | {'int': 8151} |
| `chromeRendererPssKb` | {'int': 8151} |
| `chromeRenderers` | {'int': 8151} |
| `chromeTabs` | {'int': 8151} |
| `chromeTabsProbedProfiles` | {'int': 8151} |
| `chromeUtilityPssKb` | {'int': 8151} |
| `desktopPssKb` | {'int': 8151} |
| `hostPssKb` | {'int': 8151} |
| `kind` | {'str': 8151} |
| `memAvailableKb` | {'int': 8151} |
| `memTotalKb` | {'int': 8151} |
| `otherPssKb` | {'int': 8151} |
| `processes` | {'int': 8151} |
| `pssFallbackProcesses` | {'int': 8151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8151} |
| `boundedLogPssKb` | {'int': 8151} |
| `boxNodeOtherPssKb` | {'int': 8151} |
| `cookiePersistPssKb` | {'int': 8151} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8151} |
| `execDaemonWindowProcesses` | {'int': 8151} |
| `execDaemonWindowPssKb` | {'int': 8151} |
| `kind` | {'str': 8151} |
| `playwrightServerPssKb` | {'int': 8151} |
| `playwrightWorkerPssKb` | {'int': 8151} |
| `sandHostPssKb` | {'int': 8151} |
| `sessionSyncPssKb` | {'int': 8151} |
| `supervisorPssKb` | {'int': 8151} |
| `uaGovernorPssKb` | {'int': 8151} |
| `unrecognizedNodeProcesses` | {'int': 8151} |
| `unrecognizedNodePssKb` | {'int': 8151} |
| `webBotAuthPssKb` | {'int': 8151} |
| `windowRouterPssKb` | {'int': 8151} |
| `xfcePanelPssKb` | {'int': 8151} |
| `xvfbPssKb` | {'int': 8151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1799} |
| `kind` | {'str': 1799} |
| `source` | {'str': 1799} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
