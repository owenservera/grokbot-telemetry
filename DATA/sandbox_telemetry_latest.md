# sandbox_telemetry_parse — 2026-12-22 14:04:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7624203 lines=16536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7439 |
| `process_role_sample` | 7439 |
| `store_fuse_start` | 1646 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7439} |
| `chromeGpuPssKb` | {'int': 7439} |
| `chromeOtherPssKb` | {'int': 7439} |
| `chromeProcesses` | {'int': 7439} |
| `chromeProfiles` | {'int': 7439} |
| `chromeRendererMaxPssKb` | {'int': 7439} |
| `chromeRendererPssKb` | {'int': 7439} |
| `chromeRenderers` | {'int': 7439} |
| `chromeTabs` | {'int': 7439} |
| `chromeTabsProbedProfiles` | {'int': 7439} |
| `chromeUtilityPssKb` | {'int': 7439} |
| `desktopPssKb` | {'int': 7439} |
| `hostPssKb` | {'int': 7439} |
| `kind` | {'str': 7439} |
| `memAvailableKb` | {'int': 7439} |
| `memTotalKb` | {'int': 7439} |
| `otherPssKb` | {'int': 7439} |
| `processes` | {'int': 7439} |
| `pssFallbackProcesses` | {'int': 7439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7439} |
| `boundedLogPssKb` | {'int': 7439} |
| `boxNodeOtherPssKb` | {'int': 7439} |
| `cookiePersistPssKb` | {'int': 7439} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7439} |
| `execDaemonWindowProcesses` | {'int': 7439} |
| `execDaemonWindowPssKb` | {'int': 7439} |
| `kind` | {'str': 7439} |
| `playwrightServerPssKb` | {'int': 7439} |
| `playwrightWorkerPssKb` | {'int': 7439} |
| `sandHostPssKb` | {'int': 7439} |
| `sessionSyncPssKb` | {'int': 7439} |
| `supervisorPssKb` | {'int': 7439} |
| `uaGovernorPssKb` | {'int': 7439} |
| `unrecognizedNodeProcesses` | {'int': 7439} |
| `unrecognizedNodePssKb` | {'int': 7439} |
| `webBotAuthPssKb` | {'int': 7439} |
| `windowRouterPssKb` | {'int': 7439} |
| `xfcePanelPssKb` | {'int': 7439} |
| `xvfbPssKb` | {'int': 7439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1646} |
| `kind` | {'str': 1646} |
| `source` | {'str': 1646} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
