# sandbox_telemetry_parse — 2026-12-17 17:13:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4953916 lines=10755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4830 |
| `process_role_sample` | 4830 |
| `store_fuse_start` | 1085 |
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
| `chromeBrowserPssKb` | {'int': 4830} |
| `chromeGpuPssKb` | {'int': 4830} |
| `chromeOtherPssKb` | {'int': 4830} |
| `chromeProcesses` | {'int': 4830} |
| `chromeProfiles` | {'int': 4830} |
| `chromeRendererMaxPssKb` | {'int': 4830} |
| `chromeRendererPssKb` | {'int': 4830} |
| `chromeRenderers` | {'int': 4830} |
| `chromeTabs` | {'int': 4830} |
| `chromeTabsProbedProfiles` | {'int': 4830} |
| `chromeUtilityPssKb` | {'int': 4830} |
| `desktopPssKb` | {'int': 4830} |
| `hostPssKb` | {'int': 4830} |
| `kind` | {'str': 4830} |
| `memAvailableKb` | {'int': 4830} |
| `memTotalKb` | {'int': 4830} |
| `otherPssKb` | {'int': 4830} |
| `processes` | {'int': 4830} |
| `pssFallbackProcesses` | {'int': 4830} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4830} |
| `boundedLogPssKb` | {'int': 4830} |
| `boxNodeOtherPssKb` | {'int': 4830} |
| `cookiePersistPssKb` | {'int': 4830} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4830} |
| `execDaemonWindowProcesses` | {'int': 4830} |
| `execDaemonWindowPssKb` | {'int': 4830} |
| `kind` | {'str': 4830} |
| `playwrightServerPssKb` | {'int': 4830} |
| `playwrightWorkerPssKb` | {'int': 4830} |
| `sandHostPssKb` | {'int': 4830} |
| `sessionSyncPssKb` | {'int': 4830} |
| `supervisorPssKb` | {'int': 4830} |
| `uaGovernorPssKb` | {'int': 4830} |
| `unrecognizedNodeProcesses` | {'int': 4830} |
| `unrecognizedNodePssKb` | {'int': 4830} |
| `webBotAuthPssKb` | {'int': 4830} |
| `windowRouterPssKb` | {'int': 4830} |
| `xfcePanelPssKb` | {'int': 4830} |
| `xvfbPssKb` | {'int': 4830} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1085} |
| `kind` | {'str': 1085} |
| `source` | {'str': 1085} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4830 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
