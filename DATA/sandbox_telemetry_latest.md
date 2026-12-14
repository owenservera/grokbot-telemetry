# sandbox_telemetry_parse — 2026-12-14 15:38:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1698476 lines=3750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1659 |
| `process_role_sample` | 1659 |
| `store_fuse_start` | 424 |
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
| `chromeBrowserPssKb` | {'int': 1659} |
| `chromeGpuPssKb` | {'int': 1659} |
| `chromeOtherPssKb` | {'int': 1659} |
| `chromeProcesses` | {'int': 1659} |
| `chromeProfiles` | {'int': 1659} |
| `chromeRendererMaxPssKb` | {'int': 1659} |
| `chromeRendererPssKb` | {'int': 1659} |
| `chromeRenderers` | {'int': 1659} |
| `chromeTabs` | {'int': 1659} |
| `chromeTabsProbedProfiles` | {'int': 1659} |
| `chromeUtilityPssKb` | {'int': 1659} |
| `desktopPssKb` | {'int': 1659} |
| `hostPssKb` | {'int': 1659} |
| `kind` | {'str': 1659} |
| `memAvailableKb` | {'int': 1659} |
| `memTotalKb` | {'int': 1659} |
| `otherPssKb` | {'int': 1659} |
| `processes` | {'int': 1659} |
| `pssFallbackProcesses` | {'int': 1659} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1659} |
| `boundedLogPssKb` | {'int': 1659} |
| `boxNodeOtherPssKb` | {'int': 1659} |
| `cookiePersistPssKb` | {'int': 1659} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1659} |
| `execDaemonWindowProcesses` | {'int': 1659} |
| `execDaemonWindowPssKb` | {'int': 1659} |
| `kind` | {'str': 1659} |
| `playwrightServerPssKb` | {'int': 1659} |
| `playwrightWorkerPssKb` | {'int': 1659} |
| `sandHostPssKb` | {'int': 1659} |
| `sessionSyncPssKb` | {'int': 1659} |
| `supervisorPssKb` | {'int': 1659} |
| `uaGovernorPssKb` | {'int': 1659} |
| `unrecognizedNodeProcesses` | {'int': 1659} |
| `unrecognizedNodePssKb` | {'int': 1659} |
| `webBotAuthPssKb` | {'int': 1659} |
| `windowRouterPssKb` | {'int': 1659} |
| `xfcePanelPssKb` | {'int': 1659} |
| `xvfbPssKb` | {'int': 1659} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 424} |
| `kind` | {'str': 424} |
| `source` | {'str': 424} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1659 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
