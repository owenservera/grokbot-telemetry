# sandbox_telemetry_parse — 2026-12-18 14:08:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5860913 lines=12714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5716 |
| `process_role_sample` | 5716 |
| `store_fuse_start` | 1272 |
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
| `chromeBrowserPssKb` | {'int': 5716} |
| `chromeGpuPssKb` | {'int': 5716} |
| `chromeOtherPssKb` | {'int': 5716} |
| `chromeProcesses` | {'int': 5716} |
| `chromeProfiles` | {'int': 5716} |
| `chromeRendererMaxPssKb` | {'int': 5716} |
| `chromeRendererPssKb` | {'int': 5716} |
| `chromeRenderers` | {'int': 5716} |
| `chromeTabs` | {'int': 5716} |
| `chromeTabsProbedProfiles` | {'int': 5716} |
| `chromeUtilityPssKb` | {'int': 5716} |
| `desktopPssKb` | {'int': 5716} |
| `hostPssKb` | {'int': 5716} |
| `kind` | {'str': 5716} |
| `memAvailableKb` | {'int': 5716} |
| `memTotalKb` | {'int': 5716} |
| `otherPssKb` | {'int': 5716} |
| `processes` | {'int': 5716} |
| `pssFallbackProcesses` | {'int': 5716} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5716} |
| `boundedLogPssKb` | {'int': 5716} |
| `boxNodeOtherPssKb` | {'int': 5716} |
| `cookiePersistPssKb` | {'int': 5716} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5716} |
| `execDaemonWindowProcesses` | {'int': 5716} |
| `execDaemonWindowPssKb` | {'int': 5716} |
| `kind` | {'str': 5716} |
| `playwrightServerPssKb` | {'int': 5716} |
| `playwrightWorkerPssKb` | {'int': 5716} |
| `sandHostPssKb` | {'int': 5716} |
| `sessionSyncPssKb` | {'int': 5716} |
| `supervisorPssKb` | {'int': 5716} |
| `uaGovernorPssKb` | {'int': 5716} |
| `unrecognizedNodeProcesses` | {'int': 5716} |
| `unrecognizedNodePssKb` | {'int': 5716} |
| `webBotAuthPssKb` | {'int': 5716} |
| `windowRouterPssKb` | {'int': 5716} |
| `xfcePanelPssKb` | {'int': 5716} |
| `xvfbPssKb` | {'int': 5716} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1272} |
| `kind` | {'str': 1272} |
| `source` | {'str': 1272} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5716 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
