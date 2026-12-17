# sandbox_telemetry_parse — 2026-12-17 07:46:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4515071 lines=9818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4402 |
| `process_role_sample` | 4402 |
| `store_fuse_start` | 1004 |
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
| `chromeBrowserPssKb` | {'int': 4402} |
| `chromeGpuPssKb` | {'int': 4402} |
| `chromeOtherPssKb` | {'int': 4402} |
| `chromeProcesses` | {'int': 4402} |
| `chromeProfiles` | {'int': 4402} |
| `chromeRendererMaxPssKb` | {'int': 4402} |
| `chromeRendererPssKb` | {'int': 4402} |
| `chromeRenderers` | {'int': 4402} |
| `chromeTabs` | {'int': 4402} |
| `chromeTabsProbedProfiles` | {'int': 4402} |
| `chromeUtilityPssKb` | {'int': 4402} |
| `desktopPssKb` | {'int': 4402} |
| `hostPssKb` | {'int': 4402} |
| `kind` | {'str': 4402} |
| `memAvailableKb` | {'int': 4402} |
| `memTotalKb` | {'int': 4402} |
| `otherPssKb` | {'int': 4402} |
| `processes` | {'int': 4402} |
| `pssFallbackProcesses` | {'int': 4402} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4402} |
| `boundedLogPssKb` | {'int': 4402} |
| `boxNodeOtherPssKb` | {'int': 4402} |
| `cookiePersistPssKb` | {'int': 4402} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4402} |
| `execDaemonWindowProcesses` | {'int': 4402} |
| `execDaemonWindowPssKb` | {'int': 4402} |
| `kind` | {'str': 4402} |
| `playwrightServerPssKb` | {'int': 4402} |
| `playwrightWorkerPssKb` | {'int': 4402} |
| `sandHostPssKb` | {'int': 4402} |
| `sessionSyncPssKb` | {'int': 4402} |
| `supervisorPssKb` | {'int': 4402} |
| `uaGovernorPssKb` | {'int': 4402} |
| `unrecognizedNodeProcesses` | {'int': 4402} |
| `unrecognizedNodePssKb` | {'int': 4402} |
| `webBotAuthPssKb` | {'int': 4402} |
| `windowRouterPssKb` | {'int': 4402} |
| `xfcePanelPssKb` | {'int': 4402} |
| `xvfbPssKb` | {'int': 4402} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1004} |
| `kind` | {'str': 1004} |
| `source` | {'str': 1004} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4402 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
