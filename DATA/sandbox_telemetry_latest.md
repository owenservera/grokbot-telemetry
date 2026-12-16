# sandbox_telemetry_parse — 2026-12-16 09:18:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3489793 lines=7631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3402 |
| `process_role_sample` | 3402 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3402} |
| `chromeGpuPssKb` | {'int': 3402} |
| `chromeOtherPssKb` | {'int': 3402} |
| `chromeProcesses` | {'int': 3402} |
| `chromeProfiles` | {'int': 3402} |
| `chromeRendererMaxPssKb` | {'int': 3402} |
| `chromeRendererPssKb` | {'int': 3402} |
| `chromeRenderers` | {'int': 3402} |
| `chromeTabs` | {'int': 3402} |
| `chromeTabsProbedProfiles` | {'int': 3402} |
| `chromeUtilityPssKb` | {'int': 3402} |
| `desktopPssKb` | {'int': 3402} |
| `hostPssKb` | {'int': 3402} |
| `kind` | {'str': 3402} |
| `memAvailableKb` | {'int': 3402} |
| `memTotalKb` | {'int': 3402} |
| `otherPssKb` | {'int': 3402} |
| `processes` | {'int': 3402} |
| `pssFallbackProcesses` | {'int': 3402} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3402} |
| `boundedLogPssKb` | {'int': 3402} |
| `boxNodeOtherPssKb` | {'int': 3402} |
| `cookiePersistPssKb` | {'int': 3402} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3402} |
| `execDaemonWindowProcesses` | {'int': 3402} |
| `execDaemonWindowPssKb` | {'int': 3402} |
| `kind` | {'str': 3402} |
| `playwrightServerPssKb` | {'int': 3402} |
| `playwrightWorkerPssKb` | {'int': 3402} |
| `sandHostPssKb` | {'int': 3402} |
| `sessionSyncPssKb` | {'int': 3402} |
| `supervisorPssKb` | {'int': 3402} |
| `uaGovernorPssKb` | {'int': 3402} |
| `unrecognizedNodeProcesses` | {'int': 3402} |
| `unrecognizedNodePssKb` | {'int': 3402} |
| `webBotAuthPssKb` | {'int': 3402} |
| `windowRouterPssKb` | {'int': 3402} |
| `xfcePanelPssKb` | {'int': 3402} |
| `xvfbPssKb` | {'int': 3402} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3402 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
