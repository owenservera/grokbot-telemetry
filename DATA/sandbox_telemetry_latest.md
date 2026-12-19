# sandbox_telemetry_parse — 2026-12-19 01:45:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6348853 lines=13776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6193 |
| `process_role_sample` | 6193 |
| `store_fuse_start` | 1380 |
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
| `chromeBrowserPssKb` | {'int': 6193} |
| `chromeGpuPssKb` | {'int': 6193} |
| `chromeOtherPssKb` | {'int': 6193} |
| `chromeProcesses` | {'int': 6193} |
| `chromeProfiles` | {'int': 6193} |
| `chromeRendererMaxPssKb` | {'int': 6193} |
| `chromeRendererPssKb` | {'int': 6193} |
| `chromeRenderers` | {'int': 6193} |
| `chromeTabs` | {'int': 6193} |
| `chromeTabsProbedProfiles` | {'int': 6193} |
| `chromeUtilityPssKb` | {'int': 6193} |
| `desktopPssKb` | {'int': 6193} |
| `hostPssKb` | {'int': 6193} |
| `kind` | {'str': 6193} |
| `memAvailableKb` | {'int': 6193} |
| `memTotalKb` | {'int': 6193} |
| `otherPssKb` | {'int': 6193} |
| `processes` | {'int': 6193} |
| `pssFallbackProcesses` | {'int': 6193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6193} |
| `boundedLogPssKb` | {'int': 6193} |
| `boxNodeOtherPssKb` | {'int': 6193} |
| `cookiePersistPssKb` | {'int': 6193} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6193} |
| `execDaemonWindowProcesses` | {'int': 6193} |
| `execDaemonWindowPssKb` | {'int': 6193} |
| `kind` | {'str': 6193} |
| `playwrightServerPssKb` | {'int': 6193} |
| `playwrightWorkerPssKb` | {'int': 6193} |
| `sandHostPssKb` | {'int': 6193} |
| `sessionSyncPssKb` | {'int': 6193} |
| `supervisorPssKb` | {'int': 6193} |
| `uaGovernorPssKb` | {'int': 6193} |
| `unrecognizedNodeProcesses` | {'int': 6193} |
| `unrecognizedNodePssKb` | {'int': 6193} |
| `webBotAuthPssKb` | {'int': 6193} |
| `windowRouterPssKb` | {'int': 6193} |
| `xfcePanelPssKb` | {'int': 6193} |
| `xvfbPssKb` | {'int': 6193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1380} |
| `kind` | {'str': 1380} |
| `source` | {'str': 1380} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
