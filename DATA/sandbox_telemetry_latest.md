# sandbox_telemetry_parse — 2026-12-19 01:58:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6355036 lines=13790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6199 |
| `process_role_sample` | 6199 |
| `store_fuse_start` | 1382 |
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
| `chromeBrowserPssKb` | {'int': 6199} |
| `chromeGpuPssKb` | {'int': 6199} |
| `chromeOtherPssKb` | {'int': 6199} |
| `chromeProcesses` | {'int': 6199} |
| `chromeProfiles` | {'int': 6199} |
| `chromeRendererMaxPssKb` | {'int': 6199} |
| `chromeRendererPssKb` | {'int': 6199} |
| `chromeRenderers` | {'int': 6199} |
| `chromeTabs` | {'int': 6199} |
| `chromeTabsProbedProfiles` | {'int': 6199} |
| `chromeUtilityPssKb` | {'int': 6199} |
| `desktopPssKb` | {'int': 6199} |
| `hostPssKb` | {'int': 6199} |
| `kind` | {'str': 6199} |
| `memAvailableKb` | {'int': 6199} |
| `memTotalKb` | {'int': 6199} |
| `otherPssKb` | {'int': 6199} |
| `processes` | {'int': 6199} |
| `pssFallbackProcesses` | {'int': 6199} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6199} |
| `boundedLogPssKb` | {'int': 6199} |
| `boxNodeOtherPssKb` | {'int': 6199} |
| `cookiePersistPssKb` | {'int': 6199} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6199} |
| `execDaemonWindowProcesses` | {'int': 6199} |
| `execDaemonWindowPssKb` | {'int': 6199} |
| `kind` | {'str': 6199} |
| `playwrightServerPssKb` | {'int': 6199} |
| `playwrightWorkerPssKb` | {'int': 6199} |
| `sandHostPssKb` | {'int': 6199} |
| `sessionSyncPssKb` | {'int': 6199} |
| `supervisorPssKb` | {'int': 6199} |
| `uaGovernorPssKb` | {'int': 6199} |
| `unrecognizedNodeProcesses` | {'int': 6199} |
| `unrecognizedNodePssKb` | {'int': 6199} |
| `webBotAuthPssKb` | {'int': 6199} |
| `windowRouterPssKb` | {'int': 6199} |
| `xfcePanelPssKb` | {'int': 6199} |
| `xvfbPssKb` | {'int': 6199} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1382} |
| `kind` | {'str': 1382} |
| `source` | {'str': 1382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6199 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
