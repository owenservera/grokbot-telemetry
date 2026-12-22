# sandbox_telemetry_parse — 2026-12-22 20:48:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7893951 lines=17124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7701 |
| `process_role_sample` | 7701 |
| `store_fuse_start` | 1710 |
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
| `chromeBrowserPssKb` | {'int': 7701} |
| `chromeGpuPssKb` | {'int': 7701} |
| `chromeOtherPssKb` | {'int': 7701} |
| `chromeProcesses` | {'int': 7701} |
| `chromeProfiles` | {'int': 7701} |
| `chromeRendererMaxPssKb` | {'int': 7701} |
| `chromeRendererPssKb` | {'int': 7701} |
| `chromeRenderers` | {'int': 7701} |
| `chromeTabs` | {'int': 7701} |
| `chromeTabsProbedProfiles` | {'int': 7701} |
| `chromeUtilityPssKb` | {'int': 7701} |
| `desktopPssKb` | {'int': 7701} |
| `hostPssKb` | {'int': 7701} |
| `kind` | {'str': 7701} |
| `memAvailableKb` | {'int': 7701} |
| `memTotalKb` | {'int': 7701} |
| `otherPssKb` | {'int': 7701} |
| `processes` | {'int': 7701} |
| `pssFallbackProcesses` | {'int': 7701} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7701} |
| `boundedLogPssKb` | {'int': 7701} |
| `boxNodeOtherPssKb` | {'int': 7701} |
| `cookiePersistPssKb` | {'int': 7701} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7701} |
| `execDaemonWindowProcesses` | {'int': 7701} |
| `execDaemonWindowPssKb` | {'int': 7701} |
| `kind` | {'str': 7701} |
| `playwrightServerPssKb` | {'int': 7701} |
| `playwrightWorkerPssKb` | {'int': 7701} |
| `sandHostPssKb` | {'int': 7701} |
| `sessionSyncPssKb` | {'int': 7701} |
| `supervisorPssKb` | {'int': 7701} |
| `uaGovernorPssKb` | {'int': 7701} |
| `unrecognizedNodeProcesses` | {'int': 7701} |
| `unrecognizedNodePssKb` | {'int': 7701} |
| `webBotAuthPssKb` | {'int': 7701} |
| `windowRouterPssKb` | {'int': 7701} |
| `xfcePanelPssKb` | {'int': 7701} |
| `xvfbPssKb` | {'int': 7701} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1710} |
| `kind` | {'str': 1710} |
| `source` | {'str': 1710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7701 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
