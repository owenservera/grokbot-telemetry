# sandbox_telemetry_parse — 2026-12-15 15:02:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2693323 lines=5911
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2627 |
| `process_role_sample` | 2627 |
| `store_fuse_start` | 649 |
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
| `chromeBrowserPssKb` | {'int': 2627} |
| `chromeGpuPssKb` | {'int': 2627} |
| `chromeOtherPssKb` | {'int': 2627} |
| `chromeProcesses` | {'int': 2627} |
| `chromeProfiles` | {'int': 2627} |
| `chromeRendererMaxPssKb` | {'int': 2627} |
| `chromeRendererPssKb` | {'int': 2627} |
| `chromeRenderers` | {'int': 2627} |
| `chromeTabs` | {'int': 2627} |
| `chromeTabsProbedProfiles` | {'int': 2627} |
| `chromeUtilityPssKb` | {'int': 2627} |
| `desktopPssKb` | {'int': 2627} |
| `hostPssKb` | {'int': 2627} |
| `kind` | {'str': 2627} |
| `memAvailableKb` | {'int': 2627} |
| `memTotalKb` | {'int': 2627} |
| `otherPssKb` | {'int': 2627} |
| `processes` | {'int': 2627} |
| `pssFallbackProcesses` | {'int': 2627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2627} |
| `boundedLogPssKb` | {'int': 2627} |
| `boxNodeOtherPssKb` | {'int': 2627} |
| `cookiePersistPssKb` | {'int': 2627} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2627} |
| `execDaemonWindowProcesses` | {'int': 2627} |
| `execDaemonWindowPssKb` | {'int': 2627} |
| `kind` | {'str': 2627} |
| `playwrightServerPssKb` | {'int': 2627} |
| `playwrightWorkerPssKb` | {'int': 2627} |
| `sandHostPssKb` | {'int': 2627} |
| `sessionSyncPssKb` | {'int': 2627} |
| `supervisorPssKb` | {'int': 2627} |
| `uaGovernorPssKb` | {'int': 2627} |
| `unrecognizedNodeProcesses` | {'int': 2627} |
| `unrecognizedNodePssKb` | {'int': 2627} |
| `webBotAuthPssKb` | {'int': 2627} |
| `windowRouterPssKb` | {'int': 2627} |
| `xfcePanelPssKb` | {'int': 2627} |
| `xvfbPssKb` | {'int': 2627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
