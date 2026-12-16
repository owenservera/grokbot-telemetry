# sandbox_telemetry_parse — 2026-12-16 12:02:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3602538 lines=7871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3512 |
| `process_role_sample` | 3512 |
| `store_fuse_start` | 837 |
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
| `chromeBrowserPssKb` | {'int': 3512} |
| `chromeGpuPssKb` | {'int': 3512} |
| `chromeOtherPssKb` | {'int': 3512} |
| `chromeProcesses` | {'int': 3512} |
| `chromeProfiles` | {'int': 3512} |
| `chromeRendererMaxPssKb` | {'int': 3512} |
| `chromeRendererPssKb` | {'int': 3512} |
| `chromeRenderers` | {'int': 3512} |
| `chromeTabs` | {'int': 3512} |
| `chromeTabsProbedProfiles` | {'int': 3512} |
| `chromeUtilityPssKb` | {'int': 3512} |
| `desktopPssKb` | {'int': 3512} |
| `hostPssKb` | {'int': 3512} |
| `kind` | {'str': 3512} |
| `memAvailableKb` | {'int': 3512} |
| `memTotalKb` | {'int': 3512} |
| `otherPssKb` | {'int': 3512} |
| `processes` | {'int': 3512} |
| `pssFallbackProcesses` | {'int': 3512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3512} |
| `boundedLogPssKb` | {'int': 3512} |
| `boxNodeOtherPssKb` | {'int': 3512} |
| `cookiePersistPssKb` | {'int': 3512} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3512} |
| `execDaemonWindowProcesses` | {'int': 3512} |
| `execDaemonWindowPssKb` | {'int': 3512} |
| `kind` | {'str': 3512} |
| `playwrightServerPssKb` | {'int': 3512} |
| `playwrightWorkerPssKb` | {'int': 3512} |
| `sandHostPssKb` | {'int': 3512} |
| `sessionSyncPssKb` | {'int': 3512} |
| `supervisorPssKb` | {'int': 3512} |
| `uaGovernorPssKb` | {'int': 3512} |
| `unrecognizedNodeProcesses` | {'int': 3512} |
| `unrecognizedNodePssKb` | {'int': 3512} |
| `webBotAuthPssKb` | {'int': 3512} |
| `windowRouterPssKb` | {'int': 3512} |
| `xfcePanelPssKb` | {'int': 3512} |
| `xvfbPssKb` | {'int': 3512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 837} |
| `kind` | {'str': 837} |
| `source` | {'str': 837} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
