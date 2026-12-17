# sandbox_telemetry_parse — 2026-12-17 08:32:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4557058 lines=9907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4443 |
| `process_role_sample` | 4443 |
| `store_fuse_start` | 1011 |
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
| `chromeBrowserPssKb` | {'int': 4443} |
| `chromeGpuPssKb` | {'int': 4443} |
| `chromeOtherPssKb` | {'int': 4443} |
| `chromeProcesses` | {'int': 4443} |
| `chromeProfiles` | {'int': 4443} |
| `chromeRendererMaxPssKb` | {'int': 4443} |
| `chromeRendererPssKb` | {'int': 4443} |
| `chromeRenderers` | {'int': 4443} |
| `chromeTabs` | {'int': 4443} |
| `chromeTabsProbedProfiles` | {'int': 4443} |
| `chromeUtilityPssKb` | {'int': 4443} |
| `desktopPssKb` | {'int': 4443} |
| `hostPssKb` | {'int': 4443} |
| `kind` | {'str': 4443} |
| `memAvailableKb` | {'int': 4443} |
| `memTotalKb` | {'int': 4443} |
| `otherPssKb` | {'int': 4443} |
| `processes` | {'int': 4443} |
| `pssFallbackProcesses` | {'int': 4443} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4443} |
| `boundedLogPssKb` | {'int': 4443} |
| `boxNodeOtherPssKb` | {'int': 4443} |
| `cookiePersistPssKb` | {'int': 4443} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4443} |
| `execDaemonWindowProcesses` | {'int': 4443} |
| `execDaemonWindowPssKb` | {'int': 4443} |
| `kind` | {'str': 4443} |
| `playwrightServerPssKb` | {'int': 4443} |
| `playwrightWorkerPssKb` | {'int': 4443} |
| `sandHostPssKb` | {'int': 4443} |
| `sessionSyncPssKb` | {'int': 4443} |
| `supervisorPssKb` | {'int': 4443} |
| `uaGovernorPssKb` | {'int': 4443} |
| `unrecognizedNodeProcesses` | {'int': 4443} |
| `unrecognizedNodePssKb` | {'int': 4443} |
| `webBotAuthPssKb` | {'int': 4443} |
| `windowRouterPssKb` | {'int': 4443} |
| `xfcePanelPssKb` | {'int': 4443} |
| `xvfbPssKb` | {'int': 4443} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1011} |
| `kind` | {'str': 1011} |
| `source` | {'str': 1011} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4443 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
