# sandbox_telemetry_parse — 2026-12-17 07:52:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4520202 lines=9829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4407 |
| `process_role_sample` | 4407 |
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
| `chromeBrowserPssKb` | {'int': 4407} |
| `chromeGpuPssKb` | {'int': 4407} |
| `chromeOtherPssKb` | {'int': 4407} |
| `chromeProcesses` | {'int': 4407} |
| `chromeProfiles` | {'int': 4407} |
| `chromeRendererMaxPssKb` | {'int': 4407} |
| `chromeRendererPssKb` | {'int': 4407} |
| `chromeRenderers` | {'int': 4407} |
| `chromeTabs` | {'int': 4407} |
| `chromeTabsProbedProfiles` | {'int': 4407} |
| `chromeUtilityPssKb` | {'int': 4407} |
| `desktopPssKb` | {'int': 4407} |
| `hostPssKb` | {'int': 4407} |
| `kind` | {'str': 4407} |
| `memAvailableKb` | {'int': 4407} |
| `memTotalKb` | {'int': 4407} |
| `otherPssKb` | {'int': 4407} |
| `processes` | {'int': 4407} |
| `pssFallbackProcesses` | {'int': 4407} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4407} |
| `boundedLogPssKb` | {'int': 4407} |
| `boxNodeOtherPssKb` | {'int': 4407} |
| `cookiePersistPssKb` | {'int': 4407} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4407} |
| `execDaemonWindowProcesses` | {'int': 4407} |
| `execDaemonWindowPssKb` | {'int': 4407} |
| `kind` | {'str': 4407} |
| `playwrightServerPssKb` | {'int': 4407} |
| `playwrightWorkerPssKb` | {'int': 4407} |
| `sandHostPssKb` | {'int': 4407} |
| `sessionSyncPssKb` | {'int': 4407} |
| `supervisorPssKb` | {'int': 4407} |
| `uaGovernorPssKb` | {'int': 4407} |
| `unrecognizedNodeProcesses` | {'int': 4407} |
| `unrecognizedNodePssKb` | {'int': 4407} |
| `webBotAuthPssKb` | {'int': 4407} |
| `windowRouterPssKb` | {'int': 4407} |
| `xfcePanelPssKb` | {'int': 4407} |
| `xvfbPssKb` | {'int': 4407} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4407 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
