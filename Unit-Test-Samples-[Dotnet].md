## **PressReleaseController.cs**
```sh
using System;
using AutoMapper;
using Bizwire.Api.ViewModels;
using Bizwire.Service.Dto;
using Bizwire.Service.Interfaces;
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using System.Threading.Tasks;
using Bizwire.Api.Mappers;
using Cell.Core.Enums;
using Bizwire.Common.Constants;
using Microsoft.AspNetCore.Authorization;
using System.Linq;

namespace Bizwire.Api.Controllers
{
    public class PressReleaseController : CellController
    {
        private readonly IPressReleaseService _pressReleaseService;
        private readonly IMapper _mapper;

        public PressReleaseController(
            IPressReleaseService service,
            IMapper mapper)
        {
            _pressReleaseService = service;
            _mapper = mapper;
        }

        [HttpGet("query/{skip}/{take}/{sortByField?}/{sortDirection?}/{query?}")]
        [Authorize(Roles = Role.Admin)]
        public async Task<IActionResult> Query(int skip, int take, string sortByField = "createdDate",
            SortDirection sortDirection = SortDirection.Descending, string query = null)
        {
            var results = await _pressReleaseService.Query(skip, take, sortByField, sortDirection, query);
            return Ok(_mapper.Map<QueryResultViewModel<PressReleaseViewModel>>(results));
        }

        [HttpGet("queryOrganizationPressReleases/{skip}/{take}/{sortByField?}/{sortDirection?}/{query?}")]
        [Authorize(Roles = Role.User)]
        public async Task<IActionResult> QueryOrganizationPressReleases(int skip, int take,
            string sortByField = "createdDate",
            SortDirection sortDirection = SortDirection.Descending, string query = null)
        {
            var results = await _pressReleaseService.QueryOrganizationPressReleases(skip, take, sortByField,
                sortDirection, query, OwnOrganizationId);
            return Ok(_mapper.Map<QueryResultViewModel<PressReleaseViewModel>>(results));
        }

        [HttpGet("queryPressReleaseRequest/{skip}/{take}/{sortByField?}/{sortDirection?}/{query?}")]
        [Authorize(Roles = Role.Journalist)]
        public async Task<IActionResult> QueryPressReleaseRequest(int skip, int take,
            string sortByField = "createdDate",
            SortDirection sortDirection = SortDirection.Descending, string query = null)
        {
            var results = await _pressReleaseService.QueryPressReleaseRequest(skip, take, sortByField,
                sortDirection, query, CurrentAccountId);
            return Ok(_mapper.Map<QueryResultViewModel<PressReleaseRequestViewModel>>(results));
        }

        [HttpGet("getOrganizationPressRelease")]
        [Authorize(Roles = Role.Admin)]
        public async Task<IActionResult> GetOrganizationPressRelease()
        {
            var result = await _pressReleaseService.GetOrganizationPressRelease();
            return Ok(_mapper.Map<IEnumerable<OrganizationViewModel>>(result));
        }

        [HttpPost]
        [Authorize(Roles = Role.Admin + "," + Role.User)]
        public async Task<IActionResult> Create([FromBody] PressReleaseViewModel viewModel)
        {
            if (!ModelState.IsValid)
                return BadRequest(ModelState);
            var dto = _mapper.Map<PressReleaseDto>(viewModel);
            if (CurrentRole == Role.User)
            {
                if (OwnOrganizationId == Guid.Empty)
                    throw new Exception("User must be in an organization");
                if (viewModel.Organization != null && viewModel.Organization.Id != OwnOrganizationId)
                    throw new Exception("Cannot create a press release with another organization");
                dto.OrganizationId = OwnOrganizationId;
            }
            dto.CreatorId = CurrentAccountId;
            var createdDto = await _pressReleaseService.Create(dto);
            return Ok(_mapper.Map<PressReleaseViewModel>(createdDto));
        }

        [HttpGet("{id}")]
        [Authorize]
        public async Task<IActionResult> Get(Guid id)
        {
            var pressReleaseDto = await _pressReleaseService.GetById(id);
            return Ok(_mapper.Map<PressReleaseViewModel>(pressReleaseDto));
        }

        [HttpGet("getPressReleaseRequest/{id}")]
        [Authorize(Roles = Role.Journalist)]
        public async Task<IActionResult> GetPressReleaseRequest(Guid id)
        {
            var pressReleaseRequestDto = await _pressReleaseService.GetPressReleaseRequest(id);
            return Ok(_mapper.Map<PressReleaseRequestViewModel>(pressReleaseRequestDto));
        }

        [HttpDelete("{id}")]
        [Authorize]
        public async Task<IActionResult> Delete(Guid id)
        {
            if (!await _pressReleaseService.CheckUpdatePermission(id, CurrentRole, CurrentAccountId, OwnOrganizationId))
                throw new Exception("Only creator and owner can delete a press release");
            await _pressReleaseService.Delete(id);
            return Ok();
        }

        [HttpPut]
        [Authorize(Roles = Role.User + "," + Role.Admin)]
        public async Task<IActionResult> Update([FromBody] PressReleaseViewModel viewModel)
        {
            if (!ModelState.IsValid) return BadRequest(ModelState);
            if (CurrentRole == Role.User)
            {
                if (OwnOrganizationId == Guid.Empty)
                    throw new Exception("User must be in an organization");
                if (viewModel?.Organization?.Id != OwnOrganizationId)
                    throw new Exception("Cannot create a press release with another organization");
            }
            if (!await _pressReleaseService.CheckUpdatePermission(viewModel.Id, CurrentRole, CurrentAccountId, OwnOrganizationId))
                throw new Exception("Only creator and owner can update a press release");
            var dto = _mapper.Map<PressReleaseDto>(viewModel);
            var updateDto = await _pressReleaseService.Update(dto);
            return Ok(_mapper.Map<PressReleaseViewModel>(updateDto));
        }

        [HttpGet("suggestAllNewspapers/{pressReleaseId}/{skip}/{take}/{query?}")]
        [Authorize]
        public async Task<IActionResult> SuggestAll(Guid pressReleaseId, int skip, int take, string query)
        {
            var results = await _pressReleaseService.SuggestAllNewspapers(pressReleaseId, skip, take, query);
            return Ok(_mapper.Map<QueryResultViewModel<NewspaperViewModel>>(results));
        }

        [HttpGet("suggestNewspapersMatchCategory/{pressReleaseId}/{skip}/{take}/{query?}")]
        [Authorize]
        public async Task<IActionResult> SuggestMatchCategory(Guid pressReleaseId, int skip, int take, string query)
        {
            var results = await _pressReleaseService.SuggestNewspapersMatchCategory(pressReleaseId, skip, take, query);
            return Ok(_mapper.Map<QueryResultViewModel<NewspaperViewModel>>(results));
        }

        [HttpPost("sendRequest")]
        [Authorize]
        public async Task<IActionResult> SendRequestToNewspapers([FromBody] PressReleaseRequestViewModel viewModel)
        {
            if (!ModelState.IsValid) return BadRequest(ModelState);
            if (!await _pressReleaseService.CheckUpdatePermission(viewModel.PressReleaseId, CurrentRole, CurrentAccountId, OwnOrganizationId))
                throw new Exception("Only creator and owner can send a press release request to newspapers");
            await _pressReleaseService.SendRequestToNewspapers(viewModel.PressReleaseId, _mapper.Map<IEnumerable<NewspaperDto>>(viewModel.Newspapers));
            return Ok();
        }

        [HttpGet("queryNewspapers/{pressReleaseId}/{skip}/{take}")]
        [Authorize]
        public async Task<IActionResult> QueryNewspapers(Guid pressReleaseId, int skip, int take)
        {
            var rs = await _pressReleaseService.QueryNewspapers(pressReleaseId, skip, take);
            return Ok(rs);
        }

        [HttpDelete("removeRequestForNewspaper/{pressReleaseNewspaperId}")]
        [Authorize]
        public async Task<IActionResult> RemoveRequestForNewspaper(Guid pressReleaseNewspaperId)
        {
            await _pressReleaseService.RemoveRequestForNewspaper(pressReleaseNewspaperId);
            return Ok();
        }

        [HttpPut("rejectRequest")]
        [Authorize(Roles = Role.Journalist)]
        public async Task<IActionResult> RejectRequest([FromBody] PressReleaseRequestUpdateViewModel viewModel)
        {
            if (!ModelState.IsValid)
                return BadRequest(ModelState);
            await _pressReleaseService.RejectRequest(viewModel.Id, viewModel.RejectReason);
            return Ok();
        }

        [HttpPut("publishRequest")]
        [Authorize(Roles = Role.Journalist)]
        public async Task<IActionResult> PublishRequest([FromBody] PressReleaseRequestUpdateViewModel viewModel)
        {
            if (!ModelState.IsValid)
                return BadRequest(ModelState);
            await _pressReleaseService.PublishRequest(viewModel.Id, viewModel.PublishedUrl);
            return Ok();
        }
    }
}
## **PressReleaseControllerTest.cs**
```sh
using System;
using System.Collections.Generic;
using System.Linq;
using System.Security.Claims;
using System.Text;
using System.Threading.Tasks;
using AutoMapper;
using Bizwire.Api.Controllers;
using Bizwire.Api.Mappers;
using Bizwire.Api.ViewModels;
using Bizwire.Service.Dto;
using Bizwire.Service.Interfaces;
using Bizwire.Tests.Utils;
using Cell.Core.Constants;
using Cell.Core.Enums;
using FluentAssertions;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;
using CellClaims = Bizwire.Common.Constants.CellClaims;
using AspNet.Security.OpenIdConnect.Primitives;
using Bizwire.Common.Constants;

namespace Bizwire.Tests.ApiTests
{
    public class PressReleaseControllerTest : IClassFixture<BizwireFixtures>
    {
        private readonly Mock<IPressReleaseService> _mockPresReleaseService;
        private readonly IMapper _mapper;
        private readonly PressReleaseController _pressReleaseController;

        private readonly Guid _mockOwnOrganizationId = Guid.NewGuid();
        private readonly string _mockCurrentRole = Role.User;
        private readonly string _mockCurrentAccountId = Guid.NewGuid().ToString();


        public PressReleaseControllerTest(BizwireFixtures fixtures)
        {
            _mockPresReleaseService = fixtures.MockPressReleaseService;
            _mapper = fixtures.Mapper;
            _pressReleaseController = new PressReleaseController(_mockPresReleaseService.Object, _mapper)

            {
                ControllerContext = new ControllerContext
                {
                    HttpContext = new DefaultHttpContext
                    {
                        User = new ClaimsPrincipal(new ClaimsIdentity(new[]
                        {
                            new Claim(CellClaims.OwnOrganizationId, _mockOwnOrganizationId.ToString()),
                            new Claim(OpenIdConnectConstants.Claims.Role, _mockCurrentRole),
                            new Claim(OpenIdConnectConstants.Claims.Subject, _mockCurrentAccountId),
                        }))
                    }
                }
            };
        }

        [Fact]
        public async Task Query_ShouldPass()
        {
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreatePressReleaseDtoObject);
            _mockPresReleaseService.Setup(t => t.Query(
                It.IsAny<int>(),
                It.IsAny<int>(),
                It.IsAny<string>(),
                It.IsAny<SortDirection>(),
                It.IsAny<string>()
            )).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.Query(0, 10);
            result.Should().NotBeNull();
            _mockPresReleaseService.Verify(t => t.Query(
                    It.Is<int>(x => x == 0),
                    It.Is<int>(x => x == 10),
                    It.Is<string>(x => x == "createdDate"),
                    It.Is<SortDirection>(x => x == SortDirection.Descending),
                    It.Is<string>(x => x == null)
                ), Times.Once);
            var viewResult = (QueryResultViewModel<PressReleaseViewModel>)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Count.Should().Be(mockResult.Count);
            Assert.Equal(viewResult, _mapper.Map<QueryResultViewModel<PressReleaseViewModel>>(mockResult), new QueryResultViewModelCompare<PressReleaseViewModel>());
        }

        [Fact]
        public async Task Query_OrganizationPressReleases_ShouldPass()
        {
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreatePressReleaseDtoObject);
            _mockPresReleaseService.Setup(t => t.QueryOrganizationPressReleases(
                It.IsAny<int>(),
                It.IsAny<int>(),
                It.IsAny<string>(),
                It.IsAny<SortDirection>(),
                It.IsAny<string>(),
                It.IsAny<Guid>()
            )).ReturnsAsync(mockResult);

            var result = (OkObjectResult)await _pressReleaseController.QueryOrganizationPressReleases(0, 10);
            result.Should().NotBeNull();
            _mockPresReleaseService.Verify(t => t.QueryOrganizationPressReleases(
                It.Is<int>(x => x == 0),
                It.Is<int>(x => x == 10),
                It.Is<string>(x => x == "createdDate"),
                It.Is<SortDirection>(x => x == SortDirection.Descending),
                It.Is<string>(x => x == null),
                It.Is<Guid>(x => x == _mockOwnOrganizationId)
            ), Times.Once);
            var viewResult = (QueryResultViewModel<PressReleaseViewModel>)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Count.Should().Be(mockResult.Count);
        }

        [Fact]
        public async Task Query_PressReleaseRequest_ShoulPass()
        {
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreatePressReleaseRequestDtoObject);
            _mockPresReleaseService.Setup(t => t.QueryPressReleaseRequest(
                It.IsAny<int>(),
                It.IsAny<int>(),
                It.IsAny<string>(),
                It.IsAny<SortDirection>(),
                It.IsAny<string>(),
                It.IsAny<string>()
            )).ReturnsAsync(mockResult);

            var result = (OkObjectResult)await _pressReleaseController.QueryPressReleaseRequest(0, 10);
            result.Should().NotBeNull();
            _mockPresReleaseService.Verify(t => t.QueryPressReleaseRequest(
                It.Is<int>(x => x == 0),
                It.Is<int>(x => x == 10),
                It.Is<string>(x => x == "createdDate"),
                It.Is<SortDirection>(x => x == SortDirection.Descending),
                It.Is<string>(x => x == null),
                It.Is<string>(x => x == _mockCurrentAccountId)
            ), Times.Once);
            var viewResult = (QueryResultViewModel<PressReleaseRequestViewModel>)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Count.Should().Be(mockResult.Count);
            var mockList = mockResult.Items.ToList();
            var viewList = viewResult.Items.ToList();
            viewList.Count.Should().Be(mockList.Count);
        }

        [Fact]
        public async Task Create_ShouldPass()
        {
            var mockInput = MockObjectCreator.CreatePressReleaseViewModelObject(_mockOwnOrganizationId);
            var mockResult = _mapper.Map<PressReleaseDto>(mockInput);
            _mockPresReleaseService.Setup(t => t.Create(It.IsAny<PressReleaseDto>())).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.Create(mockInput);
            result.Should().NotBeNull();
            _mockPresReleaseService.Verify(t => t.Create(It.Is<PressReleaseDto>(x => x.Id == mockInput.Id)), Times.Once);
            var viewResult = (PressReleaseViewModel)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Id.Should().Be(mockResult.Id);
            viewResult.Title.Should().Be(mockResult.Title);
            viewResult.Content.Should().Be(mockResult.Content);
            viewResult.Category.Should().NotBeNull();
            viewResult.Category.Id.Should().Be(mockResult.Category.Id);
            viewResult.Category.Name.Should().Be(mockResult.Category.Name);
            viewResult.Organization.Should().NotBeNull();
            viewResult.Organization.Id.Should().Be(mockResult.Organization.Id);
            viewResult.Organization.Name.Should().Be(mockResult.Organization.Name);
        }

        [Fact]
        public async Task Update_ShouldPass()
        {
            var mockInput = MockObjectCreator.CreatePressReleaseViewModelObject(_mockOwnOrganizationId);
            var mockResult = _mapper.Map<PressReleaseDto>(mockInput);
            _mockPresReleaseService.Setup(t => t.Update(It.IsAny<PressReleaseDto>())).ReturnsAsync(mockResult);
            _mockPresReleaseService.Setup(t => t.CheckUpdatePermission(
                It.IsAny<Guid>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<Guid>()
            )).ReturnsAsync(true);
            var result = (OkObjectResult)await _pressReleaseController.Update(mockInput);
            result.Should().NotBeNull();
            _mockPresReleaseService.Verify(t => t.CheckUpdatePermission(
                It.Is<Guid>(x => x == mockInput.Id),
                It.Is<string>(x => x == _mockCurrentRole),
                It.Is<string>(x => x == _mockCurrentAccountId),
                It.Is<Guid>(x => x == _mockOwnOrganizationId)
            ), Times.Once);
            _mockPresReleaseService.Verify(t => t.Update(
                It.Is<PressReleaseDto>(x => x.Id == mockInput.Id)
            ), Times.Once);
            var viewResult = (PressReleaseViewModel)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Id.Should().Be(mockResult.Id);
            viewResult.Title.Should().Be(mockResult.Title);
            viewResult.Content.Should().Be(mockResult.Content);
            viewResult.Category.Should().NotBeNull();
            viewResult.Category.Id.Should().Be(mockResult.Category.Id);
            viewResult.Category.Name.Should().Be(mockResult.Category.Name);
            viewResult.Organization.Should().NotBeNull();
            viewResult.Organization.Id.Should().Be(mockResult.Organization.Id);
            viewResult.Organization.Name.Should().Be(mockResult.Organization.Name);
        }

        [Fact]
        public async Task Delete_ShouldPass()
        {
            var pressReleaseId = Guid.NewGuid();
            _mockPresReleaseService.Setup(t => t.CheckUpdatePermission(
                It.IsAny<Guid>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<Guid>()
            )).ReturnsAsync(true);
            await _pressReleaseController.Delete(pressReleaseId);
            _mockPresReleaseService.Verify(t => t.CheckUpdatePermission(
                It.Is<Guid>(x => x == pressReleaseId),
                It.Is<string>(x => x == _mockCurrentRole),
                It.Is<string>(x => x == _mockCurrentAccountId),
                It.Is<Guid>(x => x == _mockOwnOrganizationId)
            ), Times.Once);
            _mockPresReleaseService.Verify(t => t.Delete(It.Is<Guid>(x => x == pressReleaseId)));
        }

        [Fact]
        public async Task Get_ShouldPass()
        {
            var mockResult = MockObjectCreator.CreatePressReleaseDtoObject();
            _mockPresReleaseService.Setup(t => t.GetById(It.IsAny<Guid>())).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.Get(mockResult.Id);
            _mockPresReleaseService.Verify(t => t.GetById(It.Is<Guid>(x => x == mockResult.Id)), Times.Once);
            result.Should().NotBeNull();
            var viewResult = (PressReleaseViewModel)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Id.Should().Be(mockResult.Id);
            viewResult.Title.Should().Be(mockResult.Title);
            viewResult.Content.Should().Be(mockResult.Content);
            viewResult.Category.Should().NotBeNull();
            viewResult.Category.Id.Should().Be(mockResult.Category.Id);
            viewResult.Category.Name.Should().Be(mockResult.Category.Name);
            viewResult.Organization.Should().NotBeNull();
            viewResult.Organization.Id.Should().Be(mockResult.Organization.Id);
            viewResult.Organization.Name.Should().Be(mockResult.Organization.Name);
        }

        [Fact]
        public async Task GetPressReleaseRequest_ShouldPass()
        {
            var mockResult = MockObjectCreator.CreatePressReleaseRequestDtoObject();
            _mockPresReleaseService.Setup(t => t.GetPressReleaseRequest(It.IsAny<Guid>())).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.GetPressReleaseRequest(mockResult.Id);
            _mockPresReleaseService.Verify(t => t.GetPressReleaseRequest(It.Is<Guid>(x => x == mockResult.Id)), Times.Once);
            result.Should().NotBeNull();
            var viewResult = (PressReleaseRequestViewModel)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Id.Should().Be(mockResult.Id);
            viewResult.Status.Should().Be(mockResult.Status);
            viewResult.PublishedUrl.Should().Be(mockResult.PublishedUrl);
            viewResult.RejectReason.Should().Be(mockResult.RejectReason);
            viewResult.PressRelease.Should().NotBeNull();
            viewResult.PressRelease.Id.Should().Be(mockResult.PressRelease.Id);
            viewResult.PressRelease.Title.Should().Be(mockResult.PressRelease.Title);
            viewResult.PressRelease.Content.Should().Be(mockResult.PressRelease.Content);
            viewResult.PressRelease.Category.Should().NotBeNull();
            viewResult.PressRelease.Category.Id.Should().Be(mockResult.PressRelease.Category.Id);
            viewResult.PressRelease.Category.Name.Should().Be(mockResult.PressRelease.Category.Name);
            viewResult.PressRelease.Organization.Should().NotBeNull();
            viewResult.PressRelease.Organization.Id.Should().Be(mockResult.PressRelease.Organization.Id);
            viewResult.PressRelease.Organization.Name.Should().Be(mockResult.PressRelease.Organization.Name);
        }

        [Fact]
        public async Task SuggestAll_ShouldPass()
        {
            var pressReleaseId = Guid.NewGuid();
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreateNewspaperDtoObject);
            _mockPresReleaseService.Setup(t => t.SuggestAllNewspapers(
                It.IsAny<Guid>(),
                It.IsAny<int>(),
                It.IsAny<int>(),
                It.IsAny<string>()
            )).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.SuggestAll(pressReleaseId, 0, 10, "");
            _mockPresReleaseService.Verify(t => t.SuggestAllNewspapers(
                It.Is<Guid>(x => x == pressReleaseId),
                It.Is<int>(x => x == 0),
                It.Is<int>(x => x == 10),
                It.Is<string>(x => x == string.Empty)
            ), Times.Once);
            result.Should().NotBeNull();
            var viewResult = (QueryResultViewModel<NewspaperViewModel>)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Count.Should().Be(mockResult.Count);
        }

        [Fact]
        public async Task SuggestMatchCategory_ShouldPass()
        {
            var pressReleaseId = Guid.NewGuid();
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreateNewspaperDtoObject);
            _mockPresReleaseService.Setup(t => t.SuggestNewspapersMatchCategory(
                It.IsAny<Guid>(),
                It.IsAny<int>(),
                It.IsAny<int>(),
                It.IsAny<string>()
            )).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.SuggestMatchCategory(pressReleaseId, 0, 10, "");
            _mockPresReleaseService.Verify(t => t.SuggestNewspapersMatchCategory(
                It.Is<Guid>(x => x == pressReleaseId),
                It.Is<int>(x => x == 0),
                It.Is<int>(x => x == 10),
                It.Is<string>(x => x == string.Empty)
            ), Times.Once);
            result.Should().NotBeNull();
            var viewResult = (QueryResultViewModel<NewspaperViewModel>)result.Value;
            viewResult.Should().NotBeNull();
            viewResult.Count.Should().Be(mockResult.Count);
            viewResult.Items.Count().Should().Be(mockResult.Items.Count());
        }

        [Fact]
        public async Task SendRequestToNewspapers_ShouldPass()
        {
            var mockInput = MockObjectCreator.CreatePressReleaseRequestViewModelObject();
            _mockPresReleaseService.Setup(t => t.CheckUpdatePermission(
                It.IsAny<Guid>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<Guid>()
            )).ReturnsAsync(true);
            await _pressReleaseController.SendRequestToNewspapers(mockInput);
            _mockPresReleaseService.Verify(t => t.CheckUpdatePermission(
                It.Is<Guid>(x => x == mockInput.PressReleaseId),
                It.Is<string>(x => x == _mockCurrentRole),
                It.Is<string>(x => x == _mockCurrentAccountId),
                It.Is<Guid>(x => x == _mockOwnOrganizationId)
            ), Times.Once);
            _mockPresReleaseService.Verify(t => t.SendRequestToNewspapers(
                It.Is<Guid>(x => x == mockInput.PressReleaseId),
                It.Is<IEnumerable<NewspaperDto>>(x => x.All(x1 => mockInput.Newspapers.Any(x2 => x1.Id == x2.Id)))
            ), Times.Once);
        }

        [Fact]
        public async Task QueryNewspapers_ShouldPass()
        {
            var pressReleaseId = Guid.NewGuid();
            var mockResult = MockObjectCreator.CreateMockQueryResult(MockObjectCreator.CreatePressReleaseRequestDtoObject);
            _mockPresReleaseService.Setup(t => t.QueryNewspapers(
                It.IsAny<Guid>(),
                It.IsAny<int>(),
                It.IsAny<int>()
            )).ReturnsAsync(mockResult);
            var result = (OkObjectResult)await _pressReleaseController.QueryNewspapers(pressReleaseId, 0, 10);
            _mockPresReleaseService.Verify(t => t.QueryNewspapers(
                It.Is<Guid>(x => x == pressReleaseId),
                It.Is<int>(x => x == 0),
                It.Is<int>(x => x == 10)
            ), Times.Once);
            result.Should().NotBeNull();
            var dtoResult = (QueryResultDto<PressReleaseRequestDto>)result.Value;
            Assert.Equal(dtoResult, mockResult);
        }

        [Fact]
        public async Task RemoveRequestForNewspaper_ShouldPass()
        {
            var pressRequestId = Guid.NewGuid();
            await _pressReleaseController.RemoveRequestForNewspaper(pressRequestId);
            _mockPresReleaseService.Verify(t => t.RemoveRequestForNewspaper(It.Is<Guid>(x => x == pressRequestId)));
        }

        [Fact]
        public async Task RejectRequest_ShouldPass()
        {
            var mockInput = MockObjectCreator.CreatePressReleaseRequestUpdateViewModelObject();
            await _pressReleaseController.RejectRequest(mockInput);
            _mockPresReleaseService.Verify(t => t.RejectRequest(It.Is<Guid>(x => x == mockInput.Id), It.Is<string>(x => x == mockInput.RejectReason)), Times.Once);
        }

        [Fact]
        public async Task PublishRequest_ShouldPass()
        {
            var mockInput = MockObjectCreator.CreatePressReleaseRequestUpdateViewModelObject();
            await _pressReleaseController.PublishRequest(mockInput);
            _mockPresReleaseService.Verify(t => t.PublishRequest(It.Is<Guid>(x => x == mockInput.Id), It.Is<string>(x => x == mockInput.PublishedUrl)), Times.Once);
        }
    }
}
```