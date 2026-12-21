# sandbox_telemetry_parse — 2026-12-21 20:18:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6877271 lines=14915
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6710 |
| `process_role_sample` | 6710 |
| `store_fuse_start` | 1483 |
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
| `chromeBrowserPssKb` | {'int': 6710} |
| `chromeGpuPssKb` | {'int': 6710} |
| `chromeOtherPssKb` | {'int': 6710} |
| `chromeProcesses` | {'int': 6710} |
| `chromeProfiles` | {'int': 6710} |
| `chromeRendererMaxPssKb` | {'int': 6710} |
| `chromeRendererPssKb` | {'int': 6710} |
| `chromeRenderers` | {'int': 6710} |
| `chromeTabs` | {'int': 6710} |
| `chromeTabsProbedProfiles` | {'int': 6710} |
| `chromeUtilityPssKb` | {'int': 6710} |
| `desktopPssKb` | {'int': 6710} |
| `hostPssKb` | {'int': 6710} |
| `kind` | {'str': 6710} |
| `memAvailableKb` | {'int': 6710} |
| `memTotalKb` | {'int': 6710} |
| `otherPssKb` | {'int': 6710} |
| `processes` | {'int': 6710} |
| `pssFallbackProcesses` | {'int': 6710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6710} |
| `boundedLogPssKb` | {'int': 6710} |
| `boxNodeOtherPssKb` | {'int': 6710} |
| `cookiePersistPssKb` | {'int': 6710} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6710} |
| `execDaemonWindowProcesses` | {'int': 6710} |
| `execDaemonWindowPssKb` | {'int': 6710} |
| `kind` | {'str': 6710} |
| `playwrightServerPssKb` | {'int': 6710} |
| `playwrightWorkerPssKb` | {'int': 6710} |
| `sandHostPssKb` | {'int': 6710} |
| `sessionSyncPssKb` | {'int': 6710} |
| `supervisorPssKb` | {'int': 6710} |
| `uaGovernorPssKb` | {'int': 6710} |
| `unrecognizedNodeProcesses` | {'int': 6710} |
| `unrecognizedNodePssKb` | {'int': 6710} |
| `webBotAuthPssKb` | {'int': 6710} |
| `windowRouterPssKb` | {'int': 6710} |
| `xfcePanelPssKb` | {'int': 6710} |
| `xvfbPssKb` | {'int': 6710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1483} |
| `kind` | {'str': 1483} |
| `source` | {'str': 1483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
