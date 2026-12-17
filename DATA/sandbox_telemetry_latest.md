# sandbox_telemetry_parse — 2026-12-17 07:55:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4523235 lines=9835
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4410 |
| `process_role_sample` | 4410 |
| `store_fuse_start` | 1005 |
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
| `chromeBrowserPssKb` | {'int': 4410} |
| `chromeGpuPssKb` | {'int': 4410} |
| `chromeOtherPssKb` | {'int': 4410} |
| `chromeProcesses` | {'int': 4410} |
| `chromeProfiles` | {'int': 4410} |
| `chromeRendererMaxPssKb` | {'int': 4410} |
| `chromeRendererPssKb` | {'int': 4410} |
| `chromeRenderers` | {'int': 4410} |
| `chromeTabs` | {'int': 4410} |
| `chromeTabsProbedProfiles` | {'int': 4410} |
| `chromeUtilityPssKb` | {'int': 4410} |
| `desktopPssKb` | {'int': 4410} |
| `hostPssKb` | {'int': 4410} |
| `kind` | {'str': 4410} |
| `memAvailableKb` | {'int': 4410} |
| `memTotalKb` | {'int': 4410} |
| `otherPssKb` | {'int': 4410} |
| `processes` | {'int': 4410} |
| `pssFallbackProcesses` | {'int': 4410} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4410} |
| `boundedLogPssKb` | {'int': 4410} |
| `boxNodeOtherPssKb` | {'int': 4410} |
| `cookiePersistPssKb` | {'int': 4410} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4410} |
| `execDaemonWindowProcesses` | {'int': 4410} |
| `execDaemonWindowPssKb` | {'int': 4410} |
| `kind` | {'str': 4410} |
| `playwrightServerPssKb` | {'int': 4410} |
| `playwrightWorkerPssKb` | {'int': 4410} |
| `sandHostPssKb` | {'int': 4410} |
| `sessionSyncPssKb` | {'int': 4410} |
| `supervisorPssKb` | {'int': 4410} |
| `uaGovernorPssKb` | {'int': 4410} |
| `unrecognizedNodeProcesses` | {'int': 4410} |
| `unrecognizedNodePssKb` | {'int': 4410} |
| `webBotAuthPssKb` | {'int': 4410} |
| `windowRouterPssKb` | {'int': 4410} |
| `xfcePanelPssKb` | {'int': 4410} |
| `xvfbPssKb` | {'int': 4410} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4410 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
