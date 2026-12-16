# sandbox_telemetry_parse — 2026-12-16 16:30:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3811385 lines=8313
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3716 |
| `process_role_sample` | 3716 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3716} |
| `chromeGpuPssKb` | {'int': 3716} |
| `chromeOtherPssKb` | {'int': 3716} |
| `chromeProcesses` | {'int': 3716} |
| `chromeProfiles` | {'int': 3716} |
| `chromeRendererMaxPssKb` | {'int': 3716} |
| `chromeRendererPssKb` | {'int': 3716} |
| `chromeRenderers` | {'int': 3716} |
| `chromeTabs` | {'int': 3716} |
| `chromeTabsProbedProfiles` | {'int': 3716} |
| `chromeUtilityPssKb` | {'int': 3716} |
| `desktopPssKb` | {'int': 3716} |
| `hostPssKb` | {'int': 3716} |
| `kind` | {'str': 3716} |
| `memAvailableKb` | {'int': 3716} |
| `memTotalKb` | {'int': 3716} |
| `otherPssKb` | {'int': 3716} |
| `processes` | {'int': 3716} |
| `pssFallbackProcesses` | {'int': 3716} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3716} |
| `boundedLogPssKb` | {'int': 3716} |
| `boxNodeOtherPssKb` | {'int': 3716} |
| `cookiePersistPssKb` | {'int': 3716} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3716} |
| `execDaemonWindowProcesses` | {'int': 3716} |
| `execDaemonWindowPssKb` | {'int': 3716} |
| `kind` | {'str': 3716} |
| `playwrightServerPssKb` | {'int': 3716} |
| `playwrightWorkerPssKb` | {'int': 3716} |
| `sandHostPssKb` | {'int': 3716} |
| `sessionSyncPssKb` | {'int': 3716} |
| `supervisorPssKb` | {'int': 3716} |
| `uaGovernorPssKb` | {'int': 3716} |
| `unrecognizedNodeProcesses` | {'int': 3716} |
| `unrecognizedNodePssKb` | {'int': 3716} |
| `webBotAuthPssKb` | {'int': 3716} |
| `windowRouterPssKb` | {'int': 3716} |
| `xfcePanelPssKb` | {'int': 3716} |
| `xvfbPssKb` | {'int': 3716} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3716 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
